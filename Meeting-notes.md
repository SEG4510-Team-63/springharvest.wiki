# Client meeting 1 - Jan 28th, 2024
## Docker Compose Issue:
* Identified an issue with Docker Compose setup due to a breaking change in Docker.
* Billy suggested ensuring the database starts before spinning up the application to resolve the issue.
* Recommended documenting troubleshooting steps for common errors like port conflicts.
## GitHub Automations:
* Discussed the need to standardize contributor processes using GitHub automations.
* Agreed to benchmark existing open-source projects on GitHub to understand best practices for managing contributions, issue tracking, and releases.
* Planned to automate tasks such as issue labeling, pull request reviews, and milestone tracking.
## Documentation Centralization:
* Emphasized the importance of centralizing project documentation for accessibility and organization.
* Considered tools like GitHub Wiki or Swim for centralized documentation.
* Highlighted the need to include setup instructions, usage guidelines, and contribution guidelines in the documentation.
## GraphQL Implementation:
* Decided to implement an example GraphQL API under the "examples" package.
* Planned to move the existing REST API submodule to a new submodule under "examples" to separate it from the GraphQL implementation.
* Agreed to follow Gradle documentation for structuring the project for multi-project builds.
## Test Coverage:
* Set a goal of achieving at least 80% test coverage for all components in SpringHarvest.
* Discussed challenges related to testing abstract code components and explored strategies to overcome them.
## Criteria Search Components:
* Explored the use of criteria search components in the project.
* Planned to implement a new entity domain under the "rest" example to practice using the search components.
## DevOps Setup:
* Identified the need to re-enable GitHub Actions after forking the repository.
* Considered SonarCloud for reporting on code quality and coverage.
* Discussed optimizing memory usage and exploring options for storing package assets.
## Next Steps:
* Implement Docker Compose fixes and document the process.
* Research and implement GitHub automations.
* Centralize project documentation using selected tools.
* Begin GraphQL API implementation and refactor REST API submodule.
* Focus on achieving test coverage goals.
* Experiment with criteria search components.
* Set up DevOps tools for continuous integration and code quality monitoring.

# Client meeting 2 - Feb 11th, 2024
Question about 80% testing, what are the important funcitons to test?
- The purpose is make the repository look more approachable to new developers since right now the abstract codes are not getting picked up => appears as untested.
- Proposal: wriet tests within packages to bring up the code coverage.

Any specific security testing requirements that team should adhere to?
- The library is focused on just components itself => no security needed. However, if needed, be free to add in.
- Question about whether or not to implement the abstract directly while building the API or just go without abstracting?
- It depends on how easy it would make the job is. There are Rest components that might be useless when developing Graph components, so the Rest can be swapped out. However, Billy stated that if integrating with other things will make it easier, by all means just do it. 

Question on should the graph API's concepts and components should be separated from the Rest's in the process of developing
- Yes, user might be concerned about taking too many dependencies into the project that cna make the memory unnessarily big and complex => Strong recommendaiton to make graphAPI a separated component under a folder.

# Client meeting 3 - Feb 25th, 2024
Showcasing what has been developed so far:
- Organized the different domains into separated folders for the comprehensiveness of the project and also for the pleasing work pattern of customer.
- Basics about queries has been implemented, nothing further.
- Reusing the logics behind the entities so the team can just focus ont he controllers.
- One benefit of graphQL is underfitting and overfitting. You get the exact data that you need.
- Customer interested in how graphQL can make very complex queries to the database.
- Billy tried the complex examples in the Rest service, but it resulted in huge overhead. Reason is the nesting of entities happening.

Showcasing the graphQL UI when testing.

- Billy suggested that tests should be implemented before diving in too far into filters or other features to build on. It is easier 
- The team stated that we are working on the abstract testing. Plan is to invode/write subclasses so we can test the abstract code

Question about the use of native queries
- Not ideal since this can result in repeated modifications in similar lines when there are changes. This should defer to the search engine.
