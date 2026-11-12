# Architecture and Data Model

Rally uses a **layered modular monolith**: an Expo/React Native app calls one Fastify API, which accesses PostgreSQL through Prisma. Firebase handles identity, R2 stores images, and Resend delivers application email. SSE and localization remain planned; Supabase is the planned database host.

This page covers [#184](https://github.com/Rally-SOEN490/Rally/issues/184), [#185](https://github.com/Rally-SOEN490/Rally/issues/185) and the database spike [#341](https://github.com/Rally-SOEN490/Rally/issues/341). The implementation baseline is [`ece7c59`](https://github.com/Rally-SOEN490/Rally/commit/ece7c591d01f82b74e3cf12a121cb169ace68282). Tool selection and hosting details are on [Infrastructure and Tools](Infrastructure-and-Tools) and [Deployment Plan and Infrastructure](Deployment-Plan-and-Infrastructure).

## Architecture and Rationale

<p align="center">
  <a href="https://github.com/user-attachments/assets/4b4a81c7-affa-421c-9f9c-cbdbb132086a">
    <img src="https://github.com/user-attachments/assets/4b4a81c7-affa-421c-9f9c-cbdbb132086a" alt="Current component architecture" width="1000" />
  </a>
</p>

Screens call the API; routes validate requests; services enforce permissions and coordinate transactions; repositories own database access. Domain rules should remain independent of Fastify, Prisma and provider SDKs. Firebase identifies the caller, while Rally checks account permissions and ownership of the specific resource. The email outbox stores durable delivery work with the business change; external delivery happens after commit.

| Decision | Why it fits Rally | Tradeoff / alternative |
| --- | --- | --- |
| One modular backend | Registration, scoring and progression share data and transaction boundaries. | Simpler operation than microservices, but modules share deployment and failures; boundaries need enforcement. |
| PostgreSQL with Prisma | Foreign keys, unique constraints and transactions fit related tournament records. Prisma supplies typed queries and versioned migrations. | Schema changes require coordinated migrations; advanced constraints may require SQL. This replaces the original MongoDB/Mongoose proposal. |
| Business operations through the API | One place enforces permissions and competition rules across clients. | More backend work than direct client database access, but less duplication of business rules. |
| SSE for future live updates | Server-to-client change notices fit scores and schedules; REST handles writes. | Requires persistent connections and reconnect handling. Multiple API instances would need shared event distribution. |

The current application retains the original overall structure. Its significant changes are the database technology and domain ownership, recorded at the end of this page.

## Domain Model

This view shows current ownership, with planned pools and playoffs highlighted in amber. Select a diagram to view it at full size.

<p align="center">
  <a href="https://github.com/user-attachments/assets/b5eb68d5-cd59-4cf2-bb4e-0385e22ad477">
    <img src="https://github.com/user-attachments/assets/b5eb68d5-cd59-4cf2-bb4e-0385e22ad477" alt="Current domain with planned pools and playoffs" width="1000" />
  </a>
</p>

A **Tournament** owns the occasion, registration window, location and shared courts. A **Division** is one competition within it, with its own type, levels, capacity and price. Planned pools and playoffs belong to a division ([#28](https://github.com/Rally-SOEN490/Rally/issues/28), [#71](https://github.com/Rally-SOEN490/Rally/issues/71)).

Teams are **tournament-specific**, following [#180](https://github.com/Rally-SOEN490/Rally/issues/180). Creating a team registers it in one division and makes its creator captain. A player may join at most one team per tournament, across all divisions. Current membership is separate from the historical roster snapshots planned below.

## Current Database

These two complementary views cover all ten existing application tables. Physical names, keys and nullability follow the [Prisma schema](https://github.com/Rally-SOEN490/Rally/blob/ece7c591d01f82b74e3cf12a121cb169ace68282/apps/api/prisma/schema.prisma) and [SQL migrations](https://github.com/Rally-SOEN490/Rally/tree/ece7c591d01f82b74e3cf12a121cb169ace68282/apps/api/prisma/migrations).

### Accounts and Supporting Tables

<p align="center">
  <a href="https://github.com/user-attachments/assets/20ebe426-fafd-401f-8e44-a62a58a24649">
    <img src="https://github.com/user-attachments/assets/20ebe426-fafd-401f-8e44-a62a58a24649" alt="Current database: accounts and supporting tables" width="950" />
  </a>
</p>

### Tournaments and Teams

<p align="center">
  <a href="https://github.com/user-attachments/assets/da5ac660-d491-456e-867a-6911ffd4d7d7">
    <img src="https://github.com/user-attachments/assets/da5ac660-d491-456e-867a-6911ffd4d7d7" alt="Current database: tournaments and teams" width="1000" />
  </a>
</p>

Existing constraints protect unique Firebase identities, normalized team names, one-team-per-player/tournament membership and tournament ownership through composite keys. Registration locks the tournament row, checks capacity and membership, then creates the team and captain membership in one transaction, preventing simultaneous requests from taking the same final place.

## Planned Database Extensions — #341

The following four views extend the existing schema for rosters, competition, scheduling and communication. Blue tables are existing references; amber tables are planned. Only key fields are shown; `?` means nullable. These are design models, not implemented migrations. Team agreement and the remaining policy decisions are tracked below. The overview connects the future concepts; the four database views then show their keys and relationships.

<p align="center">
  <a href="https://github.com/user-attachments/assets/fdc09f3e-28af-4c45-97e5-7bdab37d8736">
    <img src="https://github.com/user-attachments/assets/fdc09f3e-28af-4c45-97e5-7bdab37d8736" alt="Domain overview: implemented and planned concepts" width="1000" />
  </a>
</p>

### Rosters and Identity

<p align="center">
  <a href="https://github.com/user-attachments/assets/ffc70a6a-23ef-4c91-8518-f73f5edaa383">
    <img src="https://github.com/user-attachments/assets/ffc70a6a-23ef-4c91-8518-f73f5edaa383" alt="Planned database: rosters and identity" width="950" />
  </a>
</p>

`team_members` continues to represent current membership and captaincy. Stable participant identities support both accounts and name-only players; identities are never merged by matching names. Versioned rosters capture names and participants, and matches reference a locked version so later membership changes cannot rewrite participation history. Account claims require explicit verification.

**Tradeoff:** snapshots add storage and joins, but preserve explainable player history. Whether match credit uses the full roster or actual appearances remains a policy decision.

### Pools, Formats and Playoffs

<p align="center">
  <a href="https://github.com/user-attachments/assets/554beff7-32cf-418d-8840-c22443263dbb">
    <img src="https://github.com/user-attachments/assets/554beff7-32cf-418d-8840-c22443263dbb" alt="Planned database: pools, formats and playoffs" width="1000" />
  </a>
</p>

- **Pools and seeds:** store assignments and random-draw outcomes. Normal pools generate each team pair once; deterministic generation keys make retries safe. Prevent destructive regeneration after results exist. Cross-pool pairing remains open in [#101](https://github.com/Rally-SOEN490/Rally/issues/101).
- **Formats:** pools and rounds select immutable format versions, also pinned by matches. Store the required set, point, cap, timeout and duration settings from [#92](https://github.com/Rally-SOEN490/Rally/issues/92). Changing rules creates a new version rather than reinterpreting old results.
- **Playoffs:** retain qualification counts, ordered rounds and optional third-place matches. A match side resolves from a team, pool rank or an earlier match's winner/loser. Reject cyclic dependencies; represent byes as advancement.

**Tradeoff:** explicit versions and progression sources require more records, but make regeneration and historical results reproducible.

### Matches, Scores and Scheduling

<p align="center">
  <a href="https://github.com/user-attachments/assets/229ab214-9dba-49c0-a3aa-1ba514a3b84a">
    <img src="https://github.com/user-attachments/assets/229ab214-9dba-49c0-a3aa-1ba514a3b84a" alt="Planned database: matches, scores and scheduling" width="1000" />
  </a>
</p>

Each match belongs to one pool or playoff round. Both sides must resolve to distinct teams in the same division and their locked rosters. Composite keys enforce ownership where possible; services validate the remaining rules.

**Scores and corrections:** validate complete set scores against the pinned format and enforce the tournament's entry/confirmation mode. Only accepted results affect official outcomes. Organizer/staff assignments and score settings need companion tables; changing the mode must not alter past acceptance ([#116](https://github.com/Rally-SOEN490/Rally/issues/116), [#131](https://github.com/Rally-SOEN490/Rally/issues/131)).

For a correction:

1. Lock the division's competition state and check permissions, the expected results revision and the retry key.
2. Calculate downstream impact and require acknowledgment if qualification or the bracket changes.
3. Append the new score/set snapshot with its predecessor, actor and time. Preserve previous accepted scores.
4. Transactionally update the accepted-revision pointer, results revision, safe unstarted progression and notification work. Preserve completed downstream matches and block affected advancement pending reconciliation.

**Standings and statistics:** derive them from accepted scores, pinned rosters and versioned ranking rules. Calculated standings avoid a second editable source of truth, at the cost of read-time computation. Any future cache must be rebuildable and keyed by results/rule versions.

**Scheduling:** tournament-wide courts are shared across divisions. Slots store a match, court, start/end and optional referee team. Backfill court records from the existing court count. Use UTC timestamps, an end-after-start check and a PostgreSQL range exclusion constraint for court overlaps; adjacent slots remain valid. The exclusion constraint requires a custom SQL migration.

Schedule writes lock the tournament and check team/referee conflicts, time bounds, rest and dependency order across divisions. Check possible teams in unresolved playoff slots and recheck when they resolve. Generate after registration, place pool matches before playoffs and report unsatisfied constraints. The scheduling algorithm remains a separate spike ([#105](https://github.com/Rally-SOEN490/Rally/issues/105)).

### Notifications and Private Messages

<p align="center">
  <a href="https://github.com/user-attachments/assets/a10eeccd-cfe2-434c-a5ad-6b7b1a8c25d3">
    <img src="https://github.com/user-attachments/assets/a10eeccd-cfe2-434c-a5ad-6b7b1a8c25d3" alt="Planned database: notifications and private messages" width="950" />
  </a>
</p>

Notifications store each recipient's inbox and read state; a recipient/event key prevents duplicate delivery. Create them with the business transaction and reuse `email_outbox` when email is also required ([#145](https://github.com/Rally-SOEN490/Rally/issues/145)).

Private conversations contain exactly two accounts, with a canonical unique pair. Enforce membership on every read/write, assign message sequence numbers under a conversation lock and deduplicate send retries. Read cursors advance only through messages fetched by that member. A team page can open a private conversation without granting the whole team access ([#151](https://github.com/Rally-SOEN490/Rally/issues/151)).

**Tradeoff:** separate notification state and ordered message records add coordination, but support reliable unread counts, access control and retries.

## Compatibility and Remaining Decisions

The extensions retain current UUIDs, tournament-specific teams and existing ownership constraints. New same-division relationships require supporting compound keys. Keep related writes in PostgreSQL transactions and external service calls outside them.

**Required migration change:** current account/team deletion can cascade into competition records. Before adding historical results, revise deletion and archival flows to retain competition history while detaching or redacting personal information. Adding history tables alone does not solve this.

| Decision | Tracking |
| --- | --- |
| Agreement on the planned domain, tables and history model | [#341](https://github.com/Rally-SOEN490/Rally/issues/341), covering #184 |
| Cross-pool pairing and eligibility | [#101](https://github.com/Rally-SOEN490/Rally/issues/101) |
| Format defaults, forfeits and tie-break examples | [#178](https://github.com/Rally-SOEN490/Rally/issues/178), [#179](https://github.com/Rally-SOEN490/Rally/issues/179) |
| Roster visibility and match-count attribution | [#181](https://github.com/Rally-SOEN490/Rally/issues/181), [#182](https://github.com/Rally-SOEN490/Rally/issues/182) |
| Confirmation/disputes and downstream correction resolution | [#116](https://github.com/Rally-SOEN490/Rally/issues/116), [#131](https://github.com/Rally-SOEN490/Rally/issues/131) |
| Deletion, message retention and blocking policies | Required before dependent features are enabled |

## Architecture Changes

| Area | Original design → current or planned design | Reason / consequence | Status |
| --- | --- | --- | --- |
| Backend | Modular monolith retained | Shared transactions remain appropriate; module boundaries still need enforcement. | Implemented structure |
| Database | MongoDB/Mongoose → PostgreSQL/Prisma | Relational integrity and transactions fit Rally's data; schema migrations become explicit. [#215](https://github.com/Rally-SOEN490/Rally/issues/215), [#216](https://github.com/Rally-SOEN490/Rally/pull/216) | Implemented |
| Domain | Event → Tournament becomes Tournament → Division → Pools/Playoffs | Matches the competition hierarchy required by [#185](https://github.com/Rally-SOEN490/Rally/issues/185). | Tournaments/divisions implemented; phases planned |
| Team lifetime | Persistent teams → tournament-specific teams | Registration and membership follow the [#180](https://github.com/Rally-SOEN490/Rally/issues/180) decision; historical rosters need separate snapshots. | Current teams implemented; snapshots planned |
| Release 2 data | Extend existing tables with competition, history, schedule and communication records | Supports the dependent stories without changing the backend or database stack. [#341](https://github.com/Rally-SOEN490/Rally/issues/341) | Planned; agreement pending |

**AI-use acknowledgment:** Codex assisted the repository/issue analysis, diagrams and documentation for #184, #185 and #341.
