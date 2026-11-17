# Engineering Notebook

This notebook records the problems we hit while building Rally, the options we weighed, what we chose and why, what we rejected, and what we carried into later work. Each entry links to the issue and pull request where the discussion and evidence live.

| # | Entry | Date | Issue / PR |
|---|-------|------|------------|
| 1 | Moving from MongoDB to PostgreSQL, and the problems found along the way | Oct 17, 2026 | [#215](https://github.com/Rally-SOEN490/Rally/issues/215) / [PR #216](https://github.com/Rally-SOEN490/Rally/pull/216) |
| 2 | Cancelling the gender setting | Nov 1-2, 2026 | [#266](https://github.com/Rally-SOEN490/Rally/issues/266) / [PR #310](https://github.com/Rally-SOEN490/Rally/pull/310) |
| 3 | Merge commits instead of squash merges | Nov 8, 2026 | [#325](https://github.com/Rally-SOEN490/Rally/issues/325) / [PR #326](https://github.com/Rally-SOEN490/Rally/pull/326) |
| 4 | Cross-cutting lessons | - | - |

---

## Entry 1: Moving from MongoDB to PostgreSQL

**Issue:** [#215](https://github.com/Rally-SOEN490/Rally/issues/215) (RALLY-173) | **PR:** [#216](https://github.com/Rally-SOEN490/Rally/pull/216) | **Merged:** Oct 17, 2026 (10 commits)

### Problem
The project needed a real database behind Firebase Auth. Accounts existed only as Firebase logins, so Rally had nowhere to store its own user data (name, age confirmation, member-since date). The stack was also documented around MongoDB, and the data we expect to store (users, then teams and results) is relational.

> *Add: one sentence on why the team decided to leave MongoDB (relational data, tooling, course requirements, etc.). The PR states the switch but not the reasoning.*

### Options considered

| Option | Outcome |
|--------|---------|
| Keep MongoDB | Rejected: the team chose PostgreSQL for the relational model. |
| App talks to the database directly | Rejected: the app calls a Fastify API instead, so the database is never exposed to the client and every request can verify the Firebase token. |
| Prisma 8 (release candidate) | Rejected in favour of **Prisma 7.10**, the stable release. We did not want a release candidate under the data layer. |
| Commit the generated Prisma client | Rejected: `npm install` generates it, which keeps the repo clean. |

### Decision and rationale
PostgreSQL 17 in Docker (`rally` for development, `rally_test` for tests), a Fastify + TypeScript API in `apps/api`, and Prisma for the schema and migrations. Each feature is split into `routes.ts`, `service.ts` and `repository.ts` as required by `AGENT.md`. Every `/users` route checks the Firebase token, users can only touch their own account, and the Firebase ID is never returned.

### Iteration: what testing exposed
After the first working version, end-to-end testing (27 browser checks driven by Playwright against the Firebase Auth emulator, plus attack-style API tests) found real bugs. Each was fixed with a test.

| Problem found | Root cause | Fix |
|---------------|-----------|-----|
| Double tap on sign-up caused 500 errors | Concurrent inserts of the same user collided | Insert with `ON CONFLICT DO NOTHING` (`createMany` with `skipDuplicates`), then read the row back |
| Error responses leaked table and database names | Prisma's messages were passed to the client | New error handler logs details and returns a short generic message |
| A name containing NUL crashed the save | Control characters reached PostgreSQL | Names with control characters (NUL, line breaks, tabs) are refused |
| Names longer than 100 characters failed to save | UI allowed more than the API's limit | Inputs stop at 100 characters |
| Profile and Home showed different names | Profile read the Firebase name, Home read the database name | Both use the saved name |
| `bearer` in lower case was rejected | Auth scheme check was case-sensitive | Check is case-insensitive, as HTTP allows |

### Design problem: half-created and half-deleted accounts
Sign-up writes to Firebase and then PostgreSQL. If the second step failed, the person had a login but no Rally account and nothing fixed it. Deletion had the mirror problem: it removed only the Firebase login and left data behind.

| Option | Outcome |
|--------|---------|
| Make sign-up atomic across both systems | Not possible: they are two independent services. |
| Show an error and ask the user to retry sign-up | Rejected: the Firebase account already exists, so retrying is confusing. |
| **"Finish setting up" screen** for verified users with no Rally account | **Chosen.** It also covers accounts created before this PR and future Google/Facebook sign-in ([#41](https://github.com/Rally-SOEN490/Rally/issues/41)). |
| Delete: keep #214's behaviour (ask for the password only when Firebase demands it) | **Rejected.** That can ask for the password *after* the database row is already gone, leaving a half-deleted account. |
| Delete: always ask for the password first, then delete the PostgreSQL data, then the Firebase login | **Chosen.** Firebase can no longer refuse halfway ("requires recent login"), and because the database delete is idempotent, a failed later step can simply be retried. |

### Other decisions and accepted trade-offs
- Merged `main` (including [#214](https://github.com/Rally-SOEN490/Rally/pull/214)) and fixed what it left behind: a failing delete-account test that broke SonarQube on `main`, 29% Settings coverage (now 100%), a hard-coded placeholder email in Settings, and the wrong highlighted tab on Home.
- Deliberately left for later and recorded as known limitations: five wiki pages that still mention MongoDB; `npm audit` warnings inside Prisma's CLI dependencies (development-only); unneeded `baseUrl`/`ignoreDeprecations` settings in `apps/app/tsconfig.json`; and the rule that once teams and results exist, deleting an account must keep match history under a name like "Deleted player".

### Result
App: 131 tests, 100% coverage. API: 33 tests against real PostgreSQL, 100% coverage. SonarQube quality gate passed.

### Lessons
- Test against real services (emulator tokens, a real database). Mocks would not have found the double-tap, control-character, or error-leak bugs.
- When an operation spans two systems, design the failure path first: make each step safe to repeat, order the steps so the riskiest check happens before anything is destroyed, and give users a screen that repairs the in-between state.
- Prefer the stable release for foundational dependencies.

---

## Entry 2: Cancelling the gender setting

**Issue:** [#266](https://github.com/Rally-SOEN490/Rally/issues/266) (RALLY-194) | **PR:** [#310](https://github.com/Rally-SOEN490/Rally/pull/310) | **Merged:** Nov 2, 2026

### Problem
[RALLY-28](https://github.com/Rally-SOEN490/Rally/issues/50) added a self-declared gender setting (Male / Female / Prefer not to say) to support co-ed roster checks, with a database column, two API routes and a Settings section. On Nov 1 the team cancelled the feature. Leaving it in would keep collecting personal data we no longer had a reason to hold.

### Options considered

| Option | Outcome |
|--------|---------|
| Hide the Settings section only | Rejected: the data and API routes would remain. |
| Keep the column but stop writing to it | Rejected: it keeps stale personal data and a dead field in the schema. |
| Edit the original `20261020100000_add_gender` migration | Rejected: applied migrations are history. |
| **New migration `20261102120000_remove_gender`** that drops the column and its `users_gender_check` constraint | **Chosen.** |
| Remove the `gender-dot.svg` icon too | Rejected: it is the player card's "category" interest marker from Figma, unrelated to this setting. |
| Reopen or delete RALLY-28 | Rejected: it stays closed as history. |

### Decision and rationale
Remove the feature end to end (Settings UI, `getMyGender`/`saveMyGender`, `GET`/`PATCH /users/me/gender`, service and repository methods, tests) and drop the column with a forward-only migration. The PR documents that the migration permanently deletes stored gender values when `npm run db:deploy` runs, so no one is surprised at deploy time.

### Verification
- A repository-wide search showed `gender` remaining only in the new regression tests and the unrelated icon.
- New regression tests: both gender routes return 404; Settings no longer renders the section or its options.
- `prisma migrate diff` against a fully migrated test database reported no drift between migrations and `schema.prisma`.
- API (143 tests) and app (283 tests) suites, type checks, lint, format checks and the local CI script all passed.

### Lessons
- Removing a feature is a data-lifecycle decision, not just a UI change: remove the code, the endpoints, the column and the tests, and document the data loss.
- Migrations are append-only; fix forward instead of rewriting applied history (the same migration setup introduced in Entry 1 made this a one-file change).
- Add regression tests that prove the feature *stays* removed.

---

## Entry 3: Merge commits instead of squash merges

**Issue:** [#325](https://github.com/Rally-SOEN490/Rally/issues/325) (RALLY-235) | **PR:** [#326](https://github.com/Rally-SOEN490/Rally/pull/326) | **Merged:** Nov 8, 2026

### Problem
`CONTRIBUTING.md` requires merge commits, but the repository still allowed squash merging and the `merge-pr` agent skill still told agents to squash. The written process and the actual tooling disagreed.

> *Add: why the team prefers merge commits (for example, preserving per-commit history and the AI-use acknowledgments recorded in each commit message).*

### Options considered

| Option | Outcome |
|--------|---------|
| Leave settings as they were and rely on contributors reading `CONTRIBUTING.md` | Rejected: the agent skill actively contradicted the policy. |
| Change `CONTRIBUTING.md` to allow squashing | Rejected: the team's policy was merge commits. |
| **Enforce it in GitHub and fix the skill** | **Chosen:** the "Protect main" ruleset allows only the merge method, squash is disabled in repository settings, and `merge-pr` now uses `--merge` and stops if the repository does not allow it. |

### Verification and a known gap
The settings change was made directly on GitHub, so it is not part of the diff. It was verified by reading it back (`allowed_merge_methods: ["merge"]`, `squashMergeAllowed: false`, `mergeCommitAllowed: true`), and the reviewer re-ran those checks independently. There is no automated test for an agent skill file, and `gh pr merge --merge` cannot be tried without actually merging, so the first real merge using the skill is its test.

### Lessons
- Enforce policy in tooling, not only in documents, and make sure every automated agent or script follows the same rule.
- Settings changed outside the repository need explicit read-back evidence in the PR, because the diff will not show them.
- Be upfront in the PR about what could not be tested.

---

## Entry 4: Cross-cutting lessons

| Lesson | Where it first appeared | Where it was applied later |
|--------|------------------------|----------------------------|
| Fix forward with new migrations; never rewrite applied ones | Entry 1 (Prisma migrations introduced) | Entry 2 (`remove_gender` migration, original migration untouched) |
| Prove behaviour with regression tests, including that removed features stay removed | Entry 1 (every bug fix shipped with a test) | Entry 2 (404 and Settings tests) |
| Make multi-step operations safe to retry and order them so nothing is destroyed before a risky check | Entry 1 (create and delete across Firebase and PostgreSQL) | Entry 2 (migration documents the data loss up front) |
| Record what was *not* done and why | Entry 1 (known limitations list) | Entry 2 (icon kept, RALLY-28 kept closed), Entry 3 (untestable skill change stated) |
| Align documented process with actual tooling | Entry 3 | Ongoing |
| Disclose AI assistance and the human verification behind it | All three PRs (AI contribution level, files and verification evidence in each description) | Ongoing |

### Open items carried forward
- Update the five wiki pages that still mention MongoDB (Architecture, Infrastructure and Tools, Deployment, Budget, Performance).
- Revisit `apps/app/tsconfig.json` (`baseUrl`, `ignoreDeprecations`).
- Define "Deleted player" handling for match history once teams and results exist.