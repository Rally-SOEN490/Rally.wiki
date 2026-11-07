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

Every Fastify route checks the request against a schema before our code runs. A score with a missing set never reaches the scoring code. With Fastify's Zod plugin, the app's forms can reuse the same schemas. Each feature can live in its own plugin, so several people can work on the API at once without editing the same files. Fastify's `inject()` runs a route inside a test without starting a server. We also looked at Express 5, which more people know, but validation, logging and types would all be add-ons there.

### i18next

The app is in English and French. We use i18next with react-i18next for the screens, and expo-localization to start in the device's language. Every UI string goes in a translation file from the first screen. i18next handles French plural rules, and the API can use the same library to translate notification emails.

## Data and accounts

### Supabase

Supabase stores the application data: events, tournaments, teams, rosters, matches and player profiles. The [Budget](Budget) page plans for the Supabase free tier.

Rally's data is mostly records that point at each other. An event holds tournaments, a tournament holds registrations and matches, and player stats come from match results. Compound unique indexes enforce rules like "a team registers once per tournament". Supabase doesn't check references between collections, so the API checks that a match points at registrations from its own tournament.

### Mongoose

The API reads and writes Supabase through Mongoose. Supabase accepts documents of any shape, so Mongoose schemas are what keep everyone's code writing the same fields with the same types. They also validate documents before saving and resolve references between collections, such as loading the teams in a match.

### Firebase Authentication

Firebase handles sign-up, login, email verification and password reset, including the emails for verification and reset. We never store or hash passwords ourselves. Firebase is the trusted authentication system the [Security](Security) page refers to. Google or Facebook sign-in can be added later without changing the login system, and the free tier covers our expected users.

The app signs in with Firebase and sends the Firebase ID token with each request to our API. The API checks the token with the Firebase Admin SDK, then looks up the player in our database by their Firebase user ID. Profiles, teams and everything else stay in our database.

### Cloudflare R2

Profile photos and team logos go in Cloudflare R2. The free tier has 10 GB of storage and charges nothing for downloads, which matters because profile and team pages load images on every visit. To upload, the app asks our API, the API checks permission and returns a signed upload URL, and the app sends the file straight to R2. Photos never pass through our server.

R2 needs a card on file even on the free tier. We still preferred it to Firebase Storage, which has required the paid Blaze plan since February 2026.

## Services

### Server-sent events for live updates

Pools, the schedule, the bracket and standings refresh on their own when a score is saved. The API pushes these updates with server-sent events. Updates only go from the server to viewers, so we don't need two-way WebSockets. Browsers support server-sent events natively and reconnect on their own, and new-message alerts can use the same connection. The iOS and Android builds will need the `react-native-sse` package.

Because the API holds these connections open, it has to run on a server that stays up.

### Resend

Resend sends notification emails, such as announcements and join request results. Firebase already sends the verification and password reset emails. The free plan covers 3,000 emails a month and 100 a day.

Resend only sends to our own address until we verify a domain, so Rally needs a domain for its sending address.

## Project tools

### GitHub

The code, issues, milestones, labels and [project board](https://github.com/orgs/Rally-SOEN490/projects/1) are all on GitHub, as the course requires. Stories are issues, features are labels and iterations are milestones. Issue forms and the pull request template are in `.github/`, and the workflow is in [CONTRIBUTING.md](https://github.com/Rally-SOEN490/Rally/blob/main/CONTRIBUTING.md).

### GitHub Actions

GitHub Actions runs on every push and pull request. Today it only checks that the required repository files exist. Lint, tests and the build get added once the app is set up. How we test is on [Testing plan and continuous integration](Testing-Plan-and-Continuous-Integration).

### GitHub Wiki

The wiki holds the documentation pages the course asks for, including this one.

### Testing tools

The test libraries are on [Testing plan and continuous integration](Testing-Plan-and-Continuous-Integration) and the load-testing tools are on [Performance](Performance). Both pages list candidates, and this page will name the ones we pick.

### Code quality tools

SonarQube cloud (also known simply as SonarCloud) will be used to ensure consistent code quality by enforcing a certain code coverage threshold. It's Quality Gate feature will be used as a non-ambiguous way to determine if a PR should be merged. If a PR does not have enough test coverage on the new code, it will be prevented from being merged into the main branch.

## Hosting

Hosting for the web build and the API is covered on the deployment plan page. The API keeps live-update connections open, so it can't run on serverless functions or on a host that sleeps when idle.

AI use: The tool choices were made by the team. Claude Code researched options and pricing, and helped draft the page.
