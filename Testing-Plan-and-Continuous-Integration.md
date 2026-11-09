The developement of this software will be paired with extensive testing to achieve product confidence and ensure quality. Automated tests will run continuously in our developement pipeline to make sure the code pushed by the developers are up to standards. Unit tests will cover the code at the deepest level while a combination of other more complicated types will be in charge of the software at a wider scope. Each epic features will contain a test plan documenting a list of tests needed to be done. Unit tests will not be included in these test plans due to the sheer volume of them. The test plans are mostly designed for other testing strategies such as performance, integration testing, end-to-end, etc.

## (Update)
Following a major epic reformat during the iterations of release 1, we decided to no longer include one test plan for every epic. We realized that many epics share common elements and documenting them in different test plans would both be redundant and hard to track. Instead, we will create a test plan for each release that will constantly be updated with new tests.

# Unit Testing
Each developer is expected to write and include unit tests for their code. A pull request for a new feature will not be allowed to close without new or failing tests. These tests are used to ensure code logic at the deepest level. 

# Integration Testing
These tests make sure that the components of our software work together. For example, firebase authentification properly gives access to the right features in our backend. 

# End-to-End Testing
End-to-end tests are perfect to simulate complete user workflows. There will be less of them compared to other ones but one of them failing could quickly indicate critical errors in the system. Additionnaly, since they are ran on a running system, every UI change can be observed, making it a great addition to the UI tests. Detox and Maestro are two examples of testing tools that bridge UI and backend testing. 

We decided to go forward with Maestro since it has the advantages of being easier to learn due to its YAML format. Additionally, most of our app is driven by UI interactions, making it perfect for Maestro asserts. Thus, we can focus more on increasing code coverage rather than putting our time in setting up a complexe and deep testing environment with Detox. Maestro also has the ability to run entirely on our Github action pipeline.

(Update)
As of release 1, Maestro is not integrated in the pipeline. Instead, the E2E tests are ran on a weekly basis to make sure nothing is broken and occasionally on specific PRs with major changes. Setting up Maestro CLI ended up being more complex than initially thought. Many members of the team are instead using Maestro Desktop to manually run the E2E tests.

# UI Testing
React Native has useful libraries to test UI components. The React Native Testing Library will be used to test UI components such as buttons and error messages. 

# Performance Testing
Performance testing will be used to ensure that the application remains responsive as the amount of data and number of users increases. This will be particularly important for operations such as tournament searches, loading large tournament brackets, calculating standings, and retrieving player statistics.

These tests will measure factors such as API response time, database query performance and application responsiveness that will help identify performance bottlenecks before they affect users.

# Continuous Integration
Testing will be integrated directly into the development pipeline using GitHub Actions. Whenever a pull request is created or updated, automated checks will run to verify the changes. A pull request will only be eligible for merging once the required checks have successfully passed. This ensures that new changes do not introduce regressions into existing functionality.

The main branch will be protected so that developers cannot directly push changes to it. Changes must go through a pull request and successfully pass the required automated tests before being merged.