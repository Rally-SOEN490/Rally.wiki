# Infrastructure and tools

Each library, framework, database and tool Rally uses, and why we picked it. Choices that are still open are listed at the end. Costs are on the [Budget](Budget) page.

## Application

### Expo and React Native

We write the app once in React Native, built with Expo. The web version ships first. iOS and Android builds come later from the same code, with no date set.

We went web first because organizers share tournament links in the Montreal volleyball Facebook group. A link that opens straight in the browser gets more people in than "install our app first", and adoption is the project's biggest risk. A web release also avoids app store review and the Apple developer fee. Expo was picked over a plain web framework because the same code can still become a phone app, and the earlier [volleyball-event-organiser](https://github.com/FrancoisMartinez/volleyball-event-organiser) app was built with Expo, so parts of it can be ported.

### TypeScript

The app and the backend are both written in TypeScript. With one language, anyone on the team can work on either side, and both can share type definitions for things like tournaments, matches and scores. The bracket and scheduling code from the earlier app is already TypeScript.

### Node.js and Fastify

The backend API runs on Node.js, so it uses the same language and npm packages as the app. The web framework on top of it is Fastify.

Fastify routes use JSON schemas for request validation, with business rules enforced by application services. Feature plugins let the team organize the API into modules. Fastify's `inject()` tests routes without starting a server. Express was considered, but Fastify provides integrated schema validation, structured logging and TypeScript support.

### i18next

English and French localization is planned with i18next and react-i18next. Translation files will centralize interface text, with expo-localization supplying the initial device language. The localization runtime is not yet integrated.

## Data and accounts

### PostgreSQL and Supabase

The API stores application data in PostgreSQL through Prisma. Supabase is the planned managed PostgreSQL host; local development uses PostgreSQL in Docker. Current tables cover accounts, tournaments, divisions, teams and memberships; pool and playoff data is planned. The [Budget](Budget) page plans for the Supabase free tier.

Rally's data is mostly related records. A tournament contains divisions, and each team registers in one division. Pools and playoffs will belong to a division. Player statistics will derive from accepted match results. PostgreSQL enforces references between records, as well as rules like "a player belongs to at most one team per tournament" through foreign keys and compound unique indexes.

### Prisma

The API reads and writes the PostgreSQL database through Prisma. Prisma provides a typed client based on the database schema, and its migrations keep database changes versioned. Relations in the schema let the API query connected records, such as teams within a division. Request validation is handled by the API's schemas before data reaches the database.

### Firebase Authentication

Firebase handles sign-up, login, email verification and password reset, including the emails for verification and reset. We never store or hash passwords ourselves. Firebase is the trusted authentication system the [Security](Security) page refers to. Google or Facebook sign-in can be added later without changing the login system, and the free tier covers our expected users.

The app signs in with Firebase and sends the Firebase ID token with each request to our API. The API checks the token with the Firebase Admin SDK, then looks up the player in our database by their Firebase user ID. Profiles, teams and everything else stay in our database.

### Cloudflare R2

Profile photos are stored in Cloudflare R2. The client uploads through the API, which checks authorization, file type and size before writing to R2. The API supplies signed URLs for reading private images. Team-logo support is planned. This keeps storage credentials and upload validation on the server, at the cost of routing upload traffic through the API.

## Services

### Server-sent events for live updates

SSE is planned for pool, schedule, bracket and standings updates. REST handles writes, while a persistent server-to-client connection announces changed resources. This is simpler than bidirectional WebSockets for the planned update flow. Native builds will need a compatible SSE client. The hosting plan must support long-lived connections and reconnection.

### Resend

Resend sends notification emails, such as announcements and join request results. Firebase already sends the verification and password reset emails. The free plan covers 3,000 emails a month and 100 a day.

Resend only sends to our own address until we verify a domain, so Rally needs a domain for its sending address.

## Project tools

### GitHub

The code, issues, milestones, labels and [project board](https://github.com/orgs/Rally-SOEN490/projects/1) are all on GitHub, as the course requires. Stories are issues, features are labels and iterations are milestones. Issue forms and the pull request template are in `.github/`, and the workflow is in [CONTRIBUTING.md](https://github.com/Rally-SOEN490/Rally/blob/main/CONTRIBUTING.md).

### GitHub Actions

GitHub Actions checks required files and naming conventions, runs app/API lint and formatting checks, builds the web app, runs app and API tests with coverage, checks API types, and sends analysis to SonarCloud. The [testing plan](Testing-Plan-and-Continuous-Integration) describes the broader validation strategy.

### GitHub Wiki

The wiki holds the documentation pages the course asks for, including this one.

### Testing tools

The API uses Vitest; the app uses Jest and React Native Testing Library. Locust is planned for the load targets on [Performance](Performance).

### Code quality tools

The repository runs SonarCloud analysis with coverage reports from the app and API tests. Its quality gate supports code-quality review; merge restrictions depend on the configured branch-protection rules.

## Hosting

Hosting for the web build and the API is covered on the deployment plan page. The planned SSE support requires hosting that supports long-lived connections; an always-on API avoids idle wake-up delays during tournaments.

AI use: The tool choices were made by the team. Claude Code researched options and pricing, and helped draft the page. Codex aligned PostgreSQL/Prisma and tournament/division wording for #185.
