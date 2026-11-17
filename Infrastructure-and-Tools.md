# Infrastructure and tools

Each library, framework, database and tool Rally uses, and why we picked it. Choices that are still open are listed at the end. Costs are on the [Budget](Budget) page. This page was checked against the code on November 16, 2026.

## Application

### Expo and React Native

We write the app once in React Native, built with Expo. The web version ships first, and iOS and Android builds come later from the same code, with no date set. Screens are file-based routes with Expo Router.

We went web first because organizers share tournament links in the Montreal volleyball Facebook group. A link that opens straight in the browser gets more people in than "install our app first", and adoption is the project's biggest risk. A web release also avoids app store review and the Apple developer fee. Expo was picked over a plain web framework because the same code can still become a phone app, and the earlier [volleyball-event-organiser](https://github.com/FrancoisMartinez/volleyball-event-organiser) app was built with Expo, so parts of it can be ported.

The trade-off is that Expo Go does not work with Rally. On a simulator or phone the app runs as a development build that is installed once. Whether Expo Go or a development build suits native modules better is the subject of [#394](https://github.com/Rally-SOEN490/Rally/issues/394).

### TypeScript

The app and the backend are both written in TypeScript. With one language, anyone on the team can work on either side. The API has no build step, because Node runs the TypeScript files directly and TypeScript only checks types. The bracket and scheduling code from the earlier app is already TypeScript.

The app and the API also import one small shared folder, `apps/shared`. Today it only holds the list of profile interests. Types for tournaments, matches and scores are not shared yet.

### Node.js and Fastify

The backend API runs on Node.js, so it uses the same language and npm packages as the app. The web framework on top of it is Fastify.

Fastify routes use JSON schemas for request validation, with business rules enforced by application services. The API is split into feature modules, such as users, organizer applications, tournaments and teams. Fastify's `inject()` tests routes without starting a server. Express was considered, but Fastify provides integrated schema validation, structured logging and TypeScript support.

### i18next

English and French localization is planned with i18next and react-i18next. The package is not installed yet, so for now the English interface text lives in translation files in the app, and nothing is translated into French. When i18next is added, expo-localization will supply the initial device language.

## Data and accounts

### PostgreSQL and Supabase

The API stores application data in PostgreSQL through Prisma. Local development uses PostgreSQL in Docker Compose. Supabase is the planned managed PostgreSQL host, but nothing in the repository configures it yet. Current tables cover accounts, organizer applications, badges, tournaments, divisions, teams and memberships. Pool and playoff data is planned.

The [Budget](Budget) page plans for the Supabase free tier. Supabase's free plan pauses a project after a week of inactivity and is limited to 500 MB, so it is risky for an app that has to be up on tournament day. The paid Pro plan is US$25 per month.

Rally's data is mostly related records. A tournament contains divisions, and each team registers in one division. Pools and playoffs will belong to a division. Player statistics will derive from accepted match results. PostgreSQL enforces references between records, as well as rules like "a player belongs to at most one team per tournament" through foreign keys and compound unique indexes.

### Prisma

The API reads and writes the PostgreSQL database through Prisma. Prisma provides a typed client based on the database schema, and its migrations keep database changes versioned. Relations in the schema let the API query connected records, such as teams within a division. Request validation is handled by the API's schemas before data reaches the database.

### Firebase Authentication

Firebase handles sign-up, login, email verification and password reset, including the emails for verification and reset. We never store or hash passwords ourselves. Firebase is the trusted authentication system the [Security](Security) page refers to. Google or Facebook sign-in can be added later without changing the login system, and the free tier covers our expected users.

The app signs in with Firebase and sends the Firebase ID token with each request to our API. The API checks the token with the Firebase Admin SDK, then looks up the player in our database by their Firebase user ID. Profiles, teams and everything else stay in our database. On iOS the login is not remembered after the app is closed yet ([#318](https://github.com/Rally-SOEN490/Rally/issues/318)).

### Cloudflare R2

Profile photos are stored in Cloudflare R2. The client uploads through the API, which checks authorization, the file type (read from the file's contents) and the size before writing to R2. The API supplies signed URLs for reading private images, and they expire after 15 minutes. Team-logo support is planned. This keeps storage credentials and upload validation on the server, at the cost of routing upload traffic through the API.

## Services

### Server-sent events for live updates

SSE is planned for pool, schedule, bracket and standings updates. There is no SSE code in the repository yet. REST handles writes, while a persistent server-to-client connection announces changed resources. This is simpler than bidirectional WebSockets for the planned update flow. Native builds will need a compatible SSE client. The hosting plan must support long-lived connections and reconnection.

### Resend

Resend sends email through its HTTP API. Emails are saved in an outbox table in the same transaction as the change that needs them, and a sender retries failures, so a failed send is not lost and a retry does not send an email twice. Today the only email sent this way is the review link for organizer applications. Announcements and join request results are planned. Firebase already sends the verification and password reset emails.

The free plan covers 3,000 emails a month and 100 a day. Resend only sends to our own address until we verify a domain, so Rally needs a domain for its sending address.

## Project tools

### GitHub

The code, issues, milestones, labels and [project board](https://github.com/orgs/Rally-SOEN490/projects/1) are all on GitHub, as the course requires. Stories are issues, features are labels and iterations are milestones. Issue forms and the pull request template are in `.github/`, and the workflow is in [CONTRIBUTING.md](https://github.com/Rally-SOEN490/Rally/blob/main/CONTRIBUTING.md).

### Docker Compose

One command, `docker compose up --build --watch`, starts PostgreSQL, the API and the Expo development server together, and saving a file reloads it. The API container applies new migrations before it starts. The images are for development only, and the repository has no production image or deployment configuration yet.

### GitHub Actions

GitHub Actions checks required files and naming conventions, runs lint and formatting checks, builds the web app, runs the app and API tests with coverage (the API tests run against PostgreSQL), checks API types, and sends analysis to SonarQube Cloud. CodeQL scans the code and the workflows for security problems, and an AI-declaration check reports missing declarations (it only warns for now). Dependabot opens pull requests for npm dependencies and GitHub Actions versions every Monday, and leaves out the packages pinned by the Expo SDK. The [testing plan](Testing-Plan-and-Continuous-Integration) describes the broader validation strategy.

### GitHub Wiki

The wiki holds the documentation pages the course asks for, including this one.

### Testing tools

The API uses Vitest against a real PostgreSQL database, and the app uses Jest and React Native Testing Library. Maestro end-to-end flows are in the app. They run on a developer's computer and not yet in CI ([#353](https://github.com/Rally-SOEN490/Rally/issues/353) covers that). Locust is planned for the load targets on [Performance](Performance), and there are no Locust scripts yet.

### Code quality tools

ESLint and Prettier check both apps. File size, function size and complexity limits are warnings for now, because some existing code exceeds them. SonarQube Cloud analyses the code with coverage reports from the app and API tests, and its quality gate supports code-quality review. Merge restrictions depend on the configured branch-protection rules.

## Hosting

Hosting for the web build and the API is covered on the deployment plan page. The planned SSE support requires hosting that supports long-lived connections; an always-on API avoids idle wake-up delays during tournaments.

## Choices still open

- **Hosting:** Render for the API and Supabase for the database are planned, and neither is set up. See the [Deployment Plan](Deployment-Plan-and-Infrastructure) and [Budget](Budget).
- **Live updates:** SSE is planned and not built.
- **French:** i18next is planned and not installed.
- **Load testing:** Locust is planned and has no scripts.
- **Monitoring and alerting:** no tool is chosen. [#395](https://github.com/Rally-SOEN490/Rally/issues/395) compares options.
- **Push notifications:** [#388](https://github.com/Rally-SOEN490/Rally/issues/388) looks at Firebase Cloud Messaging and APNs.
- **Node version:** the Docker images and the GitHub Actions workflows run different Node versions, and they should be aligned.

AI use: The tool choices were made by the team. Claude Code researched options and pricing, and helped draft the page. Codex aligned PostgreSQL/Prisma and tournament/division wording for #185. Claude Code checked this page against the code on November 16, 2026.
