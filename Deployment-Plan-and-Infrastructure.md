**Related issues:** [#171](https://github.com/Rally-SOEN490/Rally/issues/171), [#172](https://github.com/Rally-SOEN490/Rally/issues/172), [#174](https://github.com/Rally-SOEN490/Rally/issues/174), [#186](https://github.com/Rally-SOEN490/Rally/issues/186), [#189](https://github.com/Rally-SOEN490/Rally/issues/189)

## Hosting Recommendation

| Component | Proposed deployment |
| --- | --- |
| Expo web application | Render Static Site |
| Fastify API and initial job processor | Paid, continuously running Render Web Service |
| Application database | PostgreSQL through Prisma, with Supabase as the proposed host |
| Authentication | Firebase Authentication |
| Photos and logos | Cloudflare R2 |
| Application emails | Resend |
| Browser notifications | Web Push |

Render provides static hosting and persistent web services, making it a practical option for the proposed architecture.

References: [Render Static Sites](https://render.com/docs/static-sites), [Render Web Services](https://render.com/docs/web-services).

### Advantages

- Limited server administration.
- One hosting platform for the frontend and API.
- Persistent connections suitable for SSE.
- Straightforward staging and production deployments.
- A containerized backend remains portable to another provider.

### Disadvantages

- The continuously running API has a recurring cost.
- Several external providers require configuration and monitoring.
- A single API instance is a failure point.
- Provider quotas and backup capabilities must be checked.

Do not use an idle-sleeping API service for live tournaments. Render's free web services have sleep and other restrictions and are not recommended by Render for production use.

Reference: [Render free-service limitations](https://render.com/docs/free).

The instance size remains provisional until load testing demonstrates that it meets Rally's target.

## Environments

| Environment | Purpose | Data and isolation |
| --- | --- | --- |
| Local development | Feature development and automated tests | Synthetic data, suitable Firebase emulation, and a local PostgreSQL database with Prisma migrations |
| Staging | Integration testing, demonstrations, stakeholder signoff, and friends/family testing | Separate credentials, Firebase project, database, and storage bucket |
| Production/pilot | Controlled alpha, beta, and eventual general release | Real data, restricted administration, backups, monitoring, and release controls |

A shared physical database cluster may be considered during early development, with separate databases and narrowly scoped credentials. This does not provide the same resource isolation as separate clusters.

Staging must not send test notifications to production users.

## Deployment Diagram

This diagram represents one environment. Staging and production use separate instances of the relevant resources.

<img width="1391" height="521" alt="deployment" src="https://github.com/user-attachments/assets/7ec13999-50b5-4a5c-a07a-c1b0fc59d9fa" />

## Deployment Prerequisites

Before the first shared deployment:

1. Record service ownership and access for at least two maintainers.
2. Configure environment-specific secrets and least-privilege database credentials.
3. Configure HTTPS, approved frontend origins, Firebase redirect domains, and R2 upload CORS.
4. Configure a verified email-sending domain.
5. Add readiness/liveness endpoints and graceful shutdown.
6. Version database migrations, data transformations, and indexes.
7. Create synthetic demonstration data.
8. Document backup and restoration procedures.
9. Verify deep links into tournament and division views.
10. Test SSE reconnection through the actual hosting configuration.

Use an Expo export mode appropriate to the routing strategy and configure hosting rewrites accordingly.

Reference: [Expo web deployment](https://docs.expo.dev/distribution/publishing-websites/).

Uploads belong in R2, not the API server's local filesystem. Keep unvalidated uploads private and verify size/type before making them available.

## Continuous Integration

Current workflows check repository files and naming conventions, lint and format the app/API, build the web app, check API types, run tests with coverage, and submit SonarCloud analysis.

As competition features are implemented, expand coverage for:

- Domain tests for tournament rules.
- API integration tests, including denied permissions.
- Database transaction and migration tests.
- Critical browser workflows.

Use React Native Testing Library for components, consistent with the existing testing page.

For the web-first release, add browser E2E coverage with a tool such as Playwright. Evaluate native testing tools when native builds enter scope.

## Release Pipeline

```text
Issue branch
    → pull request
    → automated checks and teammate review
    → merge to main
    → deploy to staging
    → smoke tests and stakeholder review
    → select an approved release revision
    → controlled production deployment
    → smoke tests, monitoring, and release record
```

Production deployment should not happen automatically on every merge.

Build immutable API images and record their digests. Promote the image tested in staging.

Web builds containing environment-specific public configuration must come from the same approved source revision, with the resulting artifacts recorded and checked.

## Database Changes and Rollback

Prefer backward-compatible changes:

1. Add new fields or structures.
2. Deploy code that tolerates old and new versions.
3. Backfill through a resumable script.
4. Verify the result.
5. Remove obsolete structures in a later release.

Apply PostgreSQL table, constraint and index changes through recorded Prisma/SQL migrations; do not change them manually in production.

For an application failure, redeploy the previous compatible API image and frontend artifact.

An application rollback does not undo database writes. Incompatible data changes require the tested recovery procedure.

A database restoration may discard legitimate activity since the backup and must be treated as a recovery action, not a routine rollback.

## Release Strategy

Release audiences are separate from technical environments. Demonstrations can use staging; real alpha tournament data belongs in a protected pilot/production environment.

Suggested tester counts below are planning assumptions, not existing commitments.

| Stage | Audience and purpose | Entry criteria | Exit evidence |
| --- | --- | --- | --- |
| Stakeholder release | Chau at each signoff | Relevant acceptance criteria implemented; staging checks pass; limitations listed | Signoff or requested changes recorded against the stories and release |
| Friends and family | Suggested 10–20 testers | Accounts, profiles, basic team/event flows, and feedback route work | Usability findings recorded; blocking problems addressed |
| Alpha | Chau's trusted clients; initially one supervised tournament | Complete tournament workflow, permission checks, recovery rehearsal, and manual fallback | Event results checked against an independent record |
| Beta | Wider invitation-only group | Alpha blockers resolved; load target met; notifications, moderation, and support ready | Stable use across agreed pilot events and reviewed feedback |
| Full release | General community, if readiness criteria are met | Stakeholder approval, operational owner, sustainable funding, policy review, and completed release scope | Handover and documented release decision |

Release dates follow the iteration schedule agreed by the team and stakeholder.

A stable beta with a complete handover plan is a valid project outcome. General release remains conditional.

## Implementation Sequence

| Order | Work package | Main dependencies |
| --- | --- | --- |
| 1 | Confirm domain policies, permissions, architecture, and budget assumptions | #168, #178–#186 |
| 2 | Scaffold Expo/Fastify, shared contracts, local setup, CI, and staging | #169–#173 |
| 3 | Prove capacity handling, roster history, brackets, and score correction | #74–#75, #101–#103, #115–#122, #175 |
| 4 | Deliver complete registration and tournament-management workflows | Accounts, Teams, Tournaments/Divisions, Brackets, Results |
| 5 | Complete remaining committed community capabilities | Statistics, awards, discovery, messaging, notification channels, moderation, languages |
| 6 | Run alpha/beta, performance tests, recovery tests, and handover | #174, #176, #189–#191 |

Test the tournament prototype against stakeholder-verified examples before polishing every screen.

AI, leagues, double elimination, online payments, and other explicitly marked extras remain optional.

Messaging, awards, web push, suggestions, nine-man, 4s, and beach are committed backlog items. They may arrive in later increments but must not silently disappear from the plan.

## Verification Before Alpha and Beta

The current [Performance](Performance) page targets:

- **200 concurrent users**
- **Average regular-request response times below 500 ms**

These are targets, not measured results.

Load tests should combine realistic browsing, registration, score writes, SSE connections, and notification work.

Record:

- Dataset size.
- Request mix.
- Test duration.
- Hosting tier.
- Error rate.
- Average and percentile latency.
- Live-update delay.
- Database and job-processing behavior.

Keep the load-testing approach aligned with the current Wiki, which identifies Locust.

### Required Correctness Scenarios

- Odd team counts, byes, forfeits, and withdrawals.
- Two-way and three-way ties.
- Concurrent acceptance of the final registration place.
- Concurrent score edits and result updates.
- Corrections after playoff generation.
- Name-only roster claims and duplicate claim attempts.
- Team roster changes without rewriting history.
- Unauthorized access to another team or tournament.
- Reconnection after a dropped live-update stream.
- Retries after notification-provider failure.
- Shared-court conflicts and reffing assignments.
- Account deletion and profile visibility.

## Notifications and Web Push

SSE updates an open application. Push notifications reach users when the page is not actively open.

Story #147 explicitly concerns web push. Implement permission handling, subscriptions, a service worker, and the required web-app manifest.

Do not assume native Expo notifications cover browsers.

On supported iOS/iPadOS versions, web push is associated with Home Screen web apps. Test the installation and permission flow on real devices.

Reference: [WebKit web-push documentation](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/).

Although the separate home-screen convenience story #164 is optional, the manifest and setup required by #147 remain in scope.

Email capacity must cover tournament-day bursts. Resend's published free tier includes 100 emails per day; one announcement to a sufficiently large tournament can exceed that limit.

Reference: [Resend pricing](https://resend.com/pricing).

## Backups and Recovery

Do not assume a database free tier includes suitable managed backups. Confirm with the selected tier and implement a supported procedure.

Reference: [Supabase backup documentation](https://supabase.com/docs/guides/platform/backups).

Document and test:

- Database backup frequency and retention.
- Restoration into an isolated environment.
- Recovery of images and relevant configuration.
- Firebase identity/account recovery procedures.
- Protection and retention of backup data.
- The maintainer responsible for incident response.

Agree recovery-time and acceptable-data-loss targets with the stakeholder.

During a live tournament, losing a full day of scores would be unacceptable. Choose a suitable recovery approach and maintain an independent manual fallback.

## Monitoring and Tournament-Day Operations

Monitor:

- API availability and error rate.
- Request latency.
- Database capacity.
- Outbox age and failed jobs.
- Email/push delivery failures.
- SSE reconnects.

Before a live pilot:

1. Prepare a timestamped schedule and results export.
2. Confirm a paper/manual score-recording procedure.
3. Assign an incident contact.
4. Avoid nonessential deployments during play.
5. Reconcile manually recorded results through audited operations after recovery.

## Budget and Ownership

The existing [Budget](Budget) page identifies an approximately **$200 project budget**.

Its free-hosting assumptions need reconciliation with the continuously running API and operational requirements.

Calculate:

```text
Project cost =
  production API monthly cost × active months
  + staging compute
  + database and backup costs
  + email plan or peak-volume costs
  + storage and request costs
  + domain
  + monitoring costs
  + contingency
```

Before purchasing services, confirm:

- Budget currency and taxes.
- Billing owner.
- Available credits.
- Remaining project duration.
- Current service quotes.

### Cost Controls

- Start with one API instance.
- Keep durable background processing in that instance until measurements justify separation.
- Use free static hosting within its limits.
- Keep development local where practical.
- Use production-like staging for release rehearsals.
- Document reduced staging availability outside testing periods.
- Set billing alerts and review spending monthly.
- Keep optional AI disabled unless its scope and cost are approved.

Do not claim that the deployment fits the budget until costs and duration have been calculated.

## Production Deployment Procedure

For every release:

1. Select the approved commit and record release scope.
2. Confirm staging checks and stakeholder acceptance.
3. Verify backups and migration compatibility.
4. Schedule deployment outside active tournament play.
5. Apply reviewed migration steps.
6. Deploy approved API and frontend artifacts.
7. Check login, browsing, registration, scoring, and live updates.
8. Check errors, job backlog, and notification delivery.
9. Roll back or disable the affected feature if release criteria fail.
10. Complete the deployment record.

Assign a release owner and a second reviewer.

## Deployment and Release Record

Release completion is recorded after the readiness checks and release decision.

| Version | Date/time | Audience/environment | Commit/artifacts | Changes and issues | Validation | Signoff | Outcome/rollback |
| --- | --- | --- | --- | --- | --- | --- | --- |
| To be recorded | — | — | — | — | — | — | — |

For each release, also record:

- Deployer and reviewer.
- Database migration version.
- Backup or recovery reference.
- Known limitations.
- Feedback and incident links.
- Follow-up work and owner.

## Stakeholder Handover

Before general release or project completion, provide:

- Access and billing ownership for every service.
- Deployment and rollback instructions.
- Backup and restore instructions.
- Monitoring and incident-response contacts.
- Known limitations and unresolved issues.
- Ongoing operating-cost estimate.
- Organizer approval and moderation procedures.
- Current architecture, domain model, and decision records.

## AI-use acknowledgment

Codex helped draft and organize this deployment plan using Rally’s issues and Wiki, and aligned the PostgreSQL/Prisma diagram and domain terminology for #185.
