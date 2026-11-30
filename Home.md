# Rally: Project Overview Summary

A centralized tournament and community platform for the Montreal volleyball community.\
Comprehensive Overview: [Document](https://docs.google.com/document/d/1D20elx2x9VlumjnlvsVgC6f4pzeUAYu0G83TGLrJm84/edit?usp=sharing)
## Problem Statement

Montreal's volleyball community is growing, but tournament information, team registration, and teammate searches are scattered across social media and messaging platforms. For example, the Montreal volleyball Facebook group has about 13.9K members who post to find teammates, join teams, and organize games. This shows strong demand, but it also means:

- Information is hard to find and spread across posts and groups.
- There is no structured system for registration, schedules, brackets, or player history.
- Existing tournament platforms are often outdated, hard to navigate, or aimed only at organizers.
- Newcomers have few ways to discover teams with open positions.

## Proposed Solution

One modern, accessible platform that combines:

- **Tournament management:** tournament info, team registration, brackets, match results, scores, tie-breaker calculations, and organizer announcements.
- **Player profiles and statistics:** tournaments played, matches, wins, losses, and results, which adds a gamification aspect.
- **Team formation:** captains post teams with open positions, and players browse and request to join.
- **Community engagement:** a single place to discover tournaments, teams, and other players.

## Competitive Landscape

| Feature | MyTeamClick | Facebook Group | Exposure Events | TeamSnap | Spond | **Our Platform** |
|---|---|---|---|---|---|---|
| Volleyball-specific | Yes | No | Yes | No | No | **Yes** |
| Montreal-focused | No | Yes | No | No | No | **Yes** |
| Tournament/bracket management | Yes | No | Yes | No | No | **Yes** |
| Team discovery / open positions | No | Yes (posts) | No | No | No | **Yes** |
| Player statistics / history | Limited | No | Limited | Limited (attendance) | Limited (attendance) | **Yes** |
| Community announcements | No | Yes (posts) | Limited | No | No | **Yes** |

**Key differentiator:** existing tools focus either on organizers (MyTeamClick, Exposure Events), on managing a single existing team (TeamSnap, Spond), or on informal community posts (Facebook). Our platform combines tournament management with a player-centered community layer.

## Risks and Mitigations

| Risk | Description | Mitigation |
|---|---|---|
| **Low adoption** | Players and organizers may stay with social media, messaging, or existing platforms. | Choose a Product Owner with strong influence, credibility, and tournament-organizing experience in the Montreal volleyball community, to boost visibility and adoption. |
| **Data privacy** | Player profiles and statistics contain personal information. | Collect only the data needed for functionality, obtain user consent, and avoid storing private information beyond what is necessary. |
| **Scoring or bracket errors** | An incorrect bracket or miscalculated score could affect outcomes and cause disputes. | Organizers can manually override scores and edit brackets, with changes clearly indicated. The project uses the MIT license to limit the team's liability for software errors. |
| **Scalability** | Heavy concurrent traffic on tournament weekends. | Select a backend and hosting approach that can handle concurrent, heavy usage, and run load tests to find and fix performance issues. |

## Technical Problem: Bracket Generation and Tie-Breaking

Tournaments differ in format, scoring system, bracket structure, and rules, so one system must accommodate different organizers.

**Mitigation:** consult the Product Owner and other Montreal tournament organizers about the formats they use. The initial scope covers the 1-3 most common formats.

**Bracket generation rules to define:**
- Seeding (random, ranked, or manual by the organizer)
- Handling eliminations with an odd number of teams
- Dividing teams into preliminary groups and advancing top teams
- Handling forfeits and withdrawals after the bracket is generated

**Tie-breaking:** define an explicit, ordered list of criteria, to be confirmed with the Product Owner.

**Evaluation criteria:**
- Correctness, manually verified with sample tournaments
- Handling of edge cases (odd team counts, forfeits, etc.)
- Performance with large brackets

## Customer and Product Owner

**Chau** is the Product Owner. He owns a private fitness and strength-conditioning business in Montreal with over 10 years of experience. He is a high-level volleyball player, an active tournament organizer, and the owner of the nine-man team SunBirds, which finished second at this year's national tournament. His experience as both player and organizer informs the project's needs.

**His goal:** a modern, centralized platform where Montreal players can discover tournaments, find teams and teammates, and stay connected with the local volleyball community.

***

## Grades

[Grades](https://liveconcordia.sharepoint.com/:f:/t/SOEN490CapstoneF26-W27/IgDs-9Xs7OAuT51bhhcVDOQdAUjQGzXG_wajoq15b6JzQsQ?e=dtmzpD)

You must log in with your Concordia credentials.
