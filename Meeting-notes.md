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
## Testing Requirements:
* Aim to achieve 80% test coverage for critical functions in the first semester.
* Existing abstract code poses a challenge for testing, especially under specific sub-modules.
* Proposal to write tests within these packages to improve code coverage.
* Encouragement for unit tests over integration tests for simplicity.
## Security Testing:
* No specific security testing requirements identified initially.
* Project focus is on components, not security features.
* Billy suggests building security features on top if deemed necessary.
## API Structure and Organization:
* Discussion on whether to integrate abstract components directly into the API.
* Billy recommends flexibility and ease of implementation.
* Suggestion to separate REST and GraphQL components to maintain modularity.
* Caution against importing unnecessary dependencies to avoid memory bloat and vulnerability risks.
* Proposal to create separate sub-modules for REST and GraphQL components.
## Task Assignment and Project Organization:
* Billy emphasizes Agile approach and encourages experimentation.
* Suggestions made to start with examples and refine structure iteratively.
* Caution about potential complexities in Gradle configurations and merge conflicts.
* Flexibility granted for individual preferences in code organization.
## Next Steps:
* Regular check-ins to review progress and address any emerging issues or challenges.
* Continual refinement of project structure and testing strategies based on feedback and evolving requirements.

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
