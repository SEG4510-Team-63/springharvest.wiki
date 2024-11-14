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
## Discussion on GraphQL Implementation:
* Billy and the team are discussing the implementation of GraphQL in their project.
* They discuss using Docker, Postgres, and Liquibase in their setup.
## Domain Logic Separation:
* Billy mentions the importance of separating the logic for different domains, such as authors and books.
## * The team plans to have each entity in a separate schema to improve understanding and organization.
## GraphQL Functionality:
* The team acknowledges that their GraphQL implementation is still basic, lacking mutations and subscriptions.
* Billy emphasizes the benefits of GraphQL in reducing over-fetching and under-fetching of data compared to REST APIs.
## Data Transfer Objects (DTOs):
Discussion about the need for DTOs (Data Transfer Objects) in GraphQL and how they differ from entities.
## Complex Use Cases:
* Billy expresses interest in exploring complex use cases for GraphQL to leverage its capabilities fully.
* The team plans to implement more complex GraphQL queries to demonstrate its potential.
## Search Functionality:
Billy suggests exploring how GraphQL can handle complex search functionalities, potentially replacing existing search modules.
## Schema Complexity Management:
They discuss using GraphQL interfaces and fragments to manage schema complexity efficiently.
## API Documentation:
* Billy mentions the possibility of documenting the GraphQL API directly within the GraphQL UI.
* They discuss the relevance of Swagger for GraphQL documentation and decide to explore it further.
* The team plans to document their GraphQL API within the GraphQL UI for developer reference.
## Task Overview:
* Gilles provided an overview of his progress on the API documentation and introspection.
* Gilles demonstrated how to use query name introspection to display API documentation.
* He discussed using comments to declare documentation on the graph schema.
## Custom Scalar Creation:
Gilles explained that custom scalar creation isn't necessary unless special functionalities are needed.
## Confirmation and Progress:
* Billy confirmed that the progress looks good.
* He expressed excitement about the project's advancement.
## Future Considerations:
* Gilles asked for feedback on the API structure.
* Billy suggested focusing on current progress rather than structure, allowing for future cleanup.
## Code Refactoring Opportunity:
* Billy highlighted the opportunity to reduce duplicated code through refactoring.
* He offered assistance with code cleanup and optimization.
## Additional Questions:
Billy assured that the current progress is satisfactory.

# Client Meeting 4 - March 10th, 2024
## Testing Issues:
* Difficulties encountered with running tests for a component.
* Tests failing on one side, requiring troubleshooting.
## Dependency Upgrades:
* Billy is working on upgrading dependencies in the Spring Harvest project.
* Encouragement for team members to keep their projects updated to prevent merge conflicts.
## Troubleshooting:
Guidance provided by Billy on removing specific plugins from project configuration to address the testing issue.
## Understanding Test Structure:
Explanation given by Billy regarding the structure of test files and their relationship to the Spring Boot application.
## Collaboration and Support:
* Assurance from Billy regarding availability for assistance outside scheduled meetings.
* Encouragement for team members to communicate openly about issues and seek help when needed.
## Testing Approaches:
Recommendation from Billy to utilize JUnit 5 annotations for unit testing instead of Spring Boot-specific annotations, considering the project's component nature.
## Syncing Problem
* Attempted to sync the repository but encountered challenges, including authorization errors.
* Discussed the need to fix the syncing issue and address the authorization error.
## Disabling Automated Version Upgrade
* Identified the need to disable the automated version upgrade triggered by GitHub actions.
* Proposed disabling the automated version upgrade to resolve the authorization error.
## Long-term Solution for Syncing and Permissions
* Discussed the need to investigate and implement a better long-term solution for syncing and permissions.
* Considered creating a special branch for pushing code to bypass authorization issues.
## Learning GitHub Actions and Workflows
* Recognized the importance of learning GitHub actions and workflows to streamline processes.
* Planned to conduct research and discuss GitHub actions and workflows in future meetings.
## Resolving Code Conflicts
* Shared strategies for resolving code conflicts within the repository.
* Emphasized the importance of collaborating on resolving code conflicts efficiently.
## GitHub Permissions and Code Owners
* Investigated GitHub permissions and the impact of the code owners' file on repository contributions.
* Identified potential issues with GitHub permissions and code owners' file settings.
## Setting Up for Open-Source Contributions
* Emphasized the importance of setting up the project for open-source contributions.
* Planned to explore and implement standard procedures for open-source contribution workflows.
## Branch Management:
* Proposal made to create a dummy branch to resolve conflicts before merging into the main branch.
* Preference expressed to integrate changes directly into the main branch to streamline the process and reduce PRs.
* Concerns raised regarding access rights and organizational constraints affecting branch management.
* Agreement reached to proceed with the current approach while addressing access issues.
## API Design and Pagination:
* Emphasis placed on optimizing API data retrieval for performance and cost efficiency.
* Discussion focused on implementing pageable responses and avoiding fetching entire datasets.
* Progress shared on extending base entity schemas for consistent data handling.
* Examples provided on using GraphQL filters and expressions for targeted data retrieval.
* Interest expressed in potentially replacing a separate search engine with GraphQL-based filtering.

# Client Meeting 5 - September 23rd, 2024 (Fall term)
## QA Requirements for the Semester:
- Billy voiced a hard requirement  of having a code coverage tool to validate that we achieve over 80% test coverage.
  - He expressed that Unit tests are acceptable, though integration tests are preferred. However, we can choose whichever way we think  is.
  - The Code coverage should apply to future features as well.
  - Expressed an in interest in implementing complex test scenarios assess their suitability.
- Advivise given to explore potential use of AI to enhance testing processes.

## Project Expectations and Logic:
- Billy’s current view on the project’s logic is positive but seeks further refinement.
- Billy’s goals for the semester include:
  - ### Query Builders: 
        - Ensure objects returned are optimized (lighter) and provide users with control over the query.
  - ### GraphQL Implementation: 
        - Develop robust GraphQL functionality, paving the way for potential code generation in the future.
  - ### Code Generation Exploration: 
        - Expressed interest exploring code generation opportunities to streamline logic, shifting complex responsibilities c to a higher protocol level.

## Code Integration Approach:
- Suggested that the code integration  into the main repository be done incrementally.
- Billy Adviced to avoid large, monolithic merges by merging frequently throughout development. This reduces the risk of a significant delay if merging is left until the end.





