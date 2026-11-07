**Baseline date:** October 6, 2026  
**Related issues:** [#168](https://github.com/Rally-SOEN490/Rally/issues/168), [#183](https://github.com/Rally-SOEN490/Rally/issues/183), [#184](https://github.com/Rally-SOEN490/Rally/issues/184), [#185](https://github.com/Rally-SOEN490/Rally/issues/185)

## Architectural Decision

Rally will use a **layered modular monolith**: one backend application organized into feature modules with clear responsibilities.

The architecture follows the technologies already recorded in [Infrastructure and Tools](Infrastructure-and-Tools):

| Component | Technology |
| --- | --- |
| Frontend | React Native with Expo, targeting web first |
| Backend | Node.js, TypeScript, and Fastify |
| Database | Supabase through Prisma |
| Authentication | Firebase Authentication |
| Image storage | Cloudflare R2 |
| Application email | Resend |
| Live updates | Server-sent events, or SSE |
| Localization | i18next and react-i18next |

This page proposes the structure and behavior of the system. It does not claim that these components have already been implemented.

## Alternatives and Tradeoffs

| Approach | Advantages | Disadvantages | Recommendation |
| --- | --- | --- | --- |
| Modular monolith | Simple deployment, shared transactions, clear feature ownership, fewer operational dependencies | Shared release cycle and backend failure domain; module boundaries require enforcement | Use this approach |
| Microservices | Independent scaling and deployment | More infrastructure, distributed consistency problems, authentication between services, and maintenance | Revisit only when a measured need exists |
| Direct client access to a backend-as-a-service database | Fast implementation of simple data screens | Business rules and permissions can become scattered across clients, functions, and database policies | Keep Rally's business operations behind its API |

Rally's most difficult operations are closely connected. Correcting a score may affect standings, playoff qualification, bracket progression, and player history. Keeping these operations within one backend simplifies coordination.

### Database Choice

Use Supabase with PostgreSQL and Prisma, as recorded in [Infrastructure and Tools](Infrastructure-and-Tools).

**Advantages:**

- PostgreSQL's relational model fits Rally's events, tournaments, registrations, matches, and player statistics.
- Foreign keys, unique constraints, and transactions help enforce data integrity.
- Prisma provides a typed database client and supports versioned schema migrations.
- Supabase provides a managed PostgreSQL service.

**Tradeoffs:**

- Schema changes require coordinated, versioned migrations.
- Concurrent operations and transactions need careful design and testing.
- Prisma's schema and migrations must stay aligned with the database.

The diagrams below assume Supabase PostgreSQL.

Reference: [Prisma transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions).

## System Layers

| Layer | Responsibilities |
| --- | --- |
| Presentation | Screens, navigation, form feedback, accessibility, translated text, and live-data refresh |
| API boundary | HTTP routes, request/response validation, authentication, rate limits, and error responses |
| Application services | Use cases, resource permissions, transaction coordination, and calls to domain logic |
| Domain | Tournament rules, score validation, standings, brackets, and scheduling constraints |
| Infrastructure | Database repositories, authentication integration, storage, email, push delivery, and logging |

### Dependency Rules

1. Screens call the API; they do not access the database.
2. Routes call application services; they do not contain tournament algorithms.
3. Domain logic does not depend on Fastify, Prisma, Firebase, or external service SDKs.
4. Infrastructure implements interfaces used by application services.
5. Shared frontend/backend packages contain public contracts and pure utilities, never credentials or database models.
6. Client-side validation improves usability; the backend remains authoritative.

## High-Level Architecture Diagram

The outbox is durable follow-up work saved with a business change. It allows notification processing to resume after a restart.

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/1dc6e91b-c72d-4f61-b336-1a39528dc4ee" />

## Feature Modules

| Module | Responsibilities |
| --- | --- |
| Identity and profiles | Identity mapping, profiles, privacy, consent, and account lifecycle |
| Teams | Memberships, captain assignments, recruitment, join requests, and invitations |
| Events and registration | Events, tournaments/divisions, registrations, roster versions, staff, and courts |
| Competition | Formats, seeding, pools, brackets, scheduling, reffing, scores, disputes, and standings |
| Statistics and awards | Player histories, totals, trends, badges, participation rank, and peer awards |
| Discovery | Event/team/player searches, tournament interest, suggestions, and home feed |
| Notifications | Announcements, preferences, in-app records, email, and web push |
| Messaging | Direct conversations, messages, and blocking |
| Platform | Organizer applications, moderation, and administrative actions |

Use Fastify plugins to organize modules, supported by explicit interfaces and import-boundary checks.

Competition initially remains one module because scheduling, scoring, and advancement share important rules.

Reference: [Fastify encapsulation](https://fastify.dev/docs/latest/Reference/Encapsulation/).

## Core Domain Decisions

### Events and Tournaments

An **Event** represents the overall occasion, such as “Summer Classic.”

A **Tournament** represents a competition/division within that event, such as “Men's A” or “Co-ed B.” Each tournament has its own registration, capacity, discipline, format, pools, bracket, and results.

A draft event can have no tournaments. Publication requires at least one.

This follows [#28](https://github.com/Rally-SOEN490/Rally/issues/28) and [#71](https://github.com/Rally-SOEN490/Rally/issues/71).

### Persistent Teams and Tournament Rosters

The proposed resolution of [#180](https://github.com/Rally-SOEN490/Rally/issues/180) is:

- A Team persists across tournaments.
- A Registration connects a team to one tournament.
- A TournamentRoster records the participants for that registration.
- Roster edits create versions until the roster lock.
- Historical participation uses the appropriate roster version.

Removing someone from today's team must not remove them from a previous tournament's history.

### Name-Only Participants

A roster participant does not need an account.

A ParticipantIdentity represents a specific person, either linked to an account or represented by a name-only entry. Roster records reference that identity.

A single-use, revocable claim links it to an account. Never merge people automatically because their names match.

### Scoped Roles

Captain, organizer, and staff are resource-specific assignments, not mutually exclusive user types.

A person may captain one team, play on another, and staff one event.

## Class Diagram: Accounts, Teams, and Registration

This is a conceptual model. It does not require one implementation class or database table per box.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/fcd1f6c7-e4ec-445b-a587-94c9f7a5a769" />

Required constraints include:

- Unique Firebase UID per account.
- Unique team/tournament registration.
- One pending join request per player/team.
- Unique roster version per registration.
- Unique score revision per match.
- One peer award per giver/recipient/tournament.
- Unique delivery keys for a business event, recipient, and channel.
- Validation that match registrations belong to the correct tournament.
- Validation that scheduled courts belong to the correct event.

Use PostgreSQL foreign keys and unique constraints where applicable, defined through Prisma schema and migrations. Application-level validation is still required for rules that cannot be expressed as database constraints.

## Critical Business Rules

### Registration Capacity

Checking available capacity and accepting a registration must be coordinated.

Two simultaneous requests must not both claim the final place. Update the registration and a shared tournament capacity counter or revision within the same controlled operation.

### Score Entry and Corrections

1. Authenticate the caller and verify permission for the match.
2. Validate set scores against the phase's stored rules.
3. Apply the tournament's confirmation policy.
4. Reject conflicting edits using an expected version.
5. Save the accepted score, audit revision, standings, safe bracket advancement, and outbox event transactionally.
6. Publish live-update notices after commit.
7. Refresh derived player statistics.

Changes affecting the same pool or bracket must contend on a shared results revision. Per-match version checks alone do not prevent inconsistent standings calculations.

Unconfirmed or disputed captain submissions do not affect official results.

If a correction changes qualification after downstream matches have started, show the impact and require an explicit resolution. Preserve completed match history and mark affected progression as requiring reconciliation.

This behavior requires agreement under [#116](https://github.com/Rally-SOEN490/Rally/issues/116).

Do not make external service calls or run parallel database operations inside one transaction.

Reference: [Prisma transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions).

### Stable Results

Persist scoring policies, tie-break policies, initial seeding, random draw results, and manual overrides.

Recalculating unchanged inputs must not randomly change rankings.

### Scheduling

Check courts, time windows, team conflicts, minimum rest, and referee assignments across the entire event.

If no valid schedule exists, report the conflicts instead of silently relaxing constraints.

Store timestamps in UTC and retain the event's time zone for display and date-boundary rules.

### Player Statistics

Accepted scores and historical roster versions are authoritative. Statistics are derived.

The proposed initial policy credits team matches to the locked tournament roster. This requires stakeholder agreement in [#182](https://github.com/Rally-SOEN490/Rally/issues/182).

Actual appearances require per-match participation records.

Account deletion must remove or redact personal data while preserving anonymized competition history under [#42](https://github.com/Rally-SOEN490/Rally/issues/42).

## Authentication and Permissions

Firebase establishes identity. Rally determines what that identity can access or change.

The API verifies Firebase ID tokens, then resolves the current Rally account status and resource assignments.

Centralize policies such as:

- `canEditTeam`
- `canManageEvent`
- `canSubmitScore`
- `canCorrectScore`
- `canViewProfile`

A global captain flag is insufficient: the user must captain the relevant team.

Public event and bracket pages expose public fields only. Other player profiles require login under [#48](https://github.com/Rally-SOEN490/Rally/issues/48) and remain subject to visibility settings.

Private data must also be excluded from search results, SSE messages, logs, and unauthorized image access.

Reference: [Firebase ID-token verification](https://firebase.google.com/docs/auth/admin/verify-id-tokens).

## Live Updates and Background Work

Use REST for writes and SSE for resource/revision notices.

Clients reload authoritative data after reconnecting. Add heartbeats, reconnect backoff, and periodic refresh as a fallback.

Private streams require authentication. Do not put Firebase bearer tokens in URLs.

Initially run a bounded outbox processor within the API process. Jobs remain durable in PostgreSQL and use leases, retries, and delivery deduplication.

External email and push delivery cannot be universally guaranteed exactly once.

If multiple API instances become necessary, introduce shared event distribution. An in-memory event bus alone cannot notify clients connected to another instance.

## Proposed Repository Structure

```text
AGENTS.md
apps/
  client/
  api/src/
    modules/
      teams/
        routes.ts
        service.ts
        domain/
        repository.ts
        mongo-repository.ts
      events/
      competition/
      ...
    infrastructure/
packages/
  contracts/
  competition/
docs/
  architecture/
  decisions/
```

This is a proposed layout, not an existing repository structure.

## Guidance for AI-Assisted Contributions

Keep a short root `AGENTS.md` and detailed architecture rules in the source repository.

The Wiki explains the design, but coding assistants may not automatically retrieve it. Their instruction files should direct them to the local architecture documents.

Written instructions must be supported by import-boundary checks, behavioral tests, and human review.

## Decisions Still Requiring Agreement

| Issue | Recommended direction |
| --- | --- |
| #180: team lifetime | Persistent teams with separate tournament roster versions |
| #181: public rosters | Explicit visibility matrix; name-only identities hidden by default |
| #182: match counts | Roster-based credit initially, subject to stakeholder approval |
| #178–#179: competition rules | Stakeholder-approved examples and versioned policies |
| #116 versus #131 | Reconcile staff correction permissions, especially after closure |
| Account and consent requirements | Align age, privacy, export, and consent rules with acceptance criteria |

Also reconcile:

- The README/#168 with the stack recorded in Infrastructure and Tools.
- Branch naming in CONTRIBUTING with the Naming Conventions Wiki.
- The proposed license changes with the currently merged license.
- French delivery timing across the relevant Wiki pages and #160.

## Architecture Changes Between Iterations

This is the proposed initial baseline.

For subsequent iterations, describe only changes to existing diagrams.

| Iteration | Diagram/component | Change | Reason and issue | Approval |
| --- | --- | --- | --- | --- |
| Initial proposal | Architecture, classes, database | First proposed baseline | #183–#185 | Pending |

If nothing changes, record:

> No architecture change this iteration.

## AI-use acknowledgment

Codex helped draft and organize this page using Rally’s issues and existing Wiki decisions.