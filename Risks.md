## Technical Risk – Complex Tournament Logic

The most significant risk to this project is the complexity of correctly implementing bracket generation and tie-breaking logic across multiple volleyball formats. Since our stakeholder, Chau, organizes tournaments of his own, any error in seeding, bracket structure or tie-break calculation could directly affect a live tournament's outcome, creating disputes among the players and organizers. This would also cause users to be hesitant to use the platform. Because tournament formats, scoring rules and tie-breaking conventions vary between organizers, there is a risk of building a system that only correctly handles the formats our team is familiar with. However, edge cases will be considered by establishing a clear set of rules on how seeding is determined, how an odd number of teams is handled, how teams are divided into preliminary groups and advance to later rounds and how forfeits or withdrawals are handled once a bracket has already been generated. Failing to do this would damage our credibility with the stakeholder and the wider Montreal volleyball community we're trying to serve.

We attacked this risk first by treating it as a defined technical problem. We scoped an initial set of 1-3 tournament formats to support based on our consultation with Chau and began documenting explicit bracket-generation rules for each format, along with an ordered list of tie-breaking criteria to apply when teams are ranked equally. This will be evaluated using manually verified sample tournaments, tests for edge cases and performance testing with large brackets.

## Adoption Risk – Low Adoption by Players and Organizers

Another significant risk to this project is that the platform may struggle to attract enough users. Players and organizers in the Montreal volleyball community may already rely on social media, messaging platforms or existing tournament platforms to run their events, and they have little incentive to switch unless our platform offers clear value. Without a critical mass of organizers creating tournaments and players joining them, the platform would have little practical use, and the effort invested in building it would not serve the community we're trying to reach.

We handle this risk by selecting a Product Owner who has strong influence and credibility within the Montreal volleyball community, as well as extensive experience organizing volleyball tournaments. Their connections and knowledge of the community will help increase the project's visibility, credibility and adoption among potential users.

## Privacy Risk – Data Privacy for Player Statistics

Player profiles can contain personal information, which introduces privacy risks if it is not handled carefully. Mishandling this data, whether through excessive collection or inadequate protection, could expose players' personal information and cause them to lose trust in the platform, making them less willing to create profiles or participate.

We handle this risk by minimizing the amount of personal data collected, gathering only what is necessary for the platform's functionality. We will also obtain user consent for the data we collect and avoid storing any private information beyond what is necessary.

## Performance Risk – Scalability During High-Traffic Tournament Weekends

Tournament weekends are likely to produce sharp spikes in traffic, as many players, organizers and spectators check brackets, schedules and live scores at the same time. If the platform cannot handle this concurrent usage, slow responses or outages could occur during live events, which is exactly when users depend on it most.

We handle this risk by planning to select a backend and hosting approach capable of handling concurrent and heavy usage. A load test will be conducted to identify and address any performance issues before they affect a live tournament.