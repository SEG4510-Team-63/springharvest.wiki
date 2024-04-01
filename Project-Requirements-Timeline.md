# High Level Requirements
* Fork the original repository and setup the project locally to avoid conflicts when changes are made.
* Benchmark open-source projects on GitHub to understand how to structure SpringHarvest for open-source contributions. This includes setting up automations for issue tracking, pull requests, labeling, milestones, etc.
* Centralize documentation for SpringHarvest, making it accessible to contributors and users. Explore tools like GitHub Wiki or Swim for documentation management.
* GraphQL is a major concept with multiple steps. Start by creating an example API under the "examples" package for GraphQL. Move existing REST examples to a separate submodule. This will involve multiple stages and discussion on abstracting the solution.
* Aim for at least 80% test coverage for all components in SpringHarvest. Investigate testing strategies for abstract code submodules.
* Implement and learn the criteria search components by creating a new entity domain under the "rest" example. Explore ways to extend criteria search capabilities beyond one degree of separation.
* Re-enable GitHub Actions for the forked repository. Explore SonarCloud for reporting on code quality and coverage. Investigate memory usage optimization and decide on the storage location for package assets (MavenCentral, GitHub, Nexus, etc.).

# Client Meeting 1 - Jan 28th, 2024
## Fixing Docker Compose Issue
* Due to a breaking change in Docker, ensure that the Docker Compose setup works smoothly by starting the database first and then spinning up the application.
* Document the necessary steps to fix the Docker Compose issue, including troubleshooting steps for common errors like port conflicts.
## Setup GitHub Automation
* Standardize contributor processes by setting up GitHub automations.
* Benchmark existing open-source projects on GitHub to understand how contributions are managed, issues are tracked, and releases are created and documented.
* Automate tasks such as issue labeling, pull request reviews, and milestone tracking to streamline the contribution process.
## Document Centralization
* Centralize project documentation to make it accessible and organized.
* Explore tools like GitHub Wiki or Swim for centralized documentation.
* Ensure that documentation includes setup instructions, usage guidelines, and contribution guidelines.
## Implement GraphQl Example API
* Create an example API using GraphQL under the "examples" package.
* Move the existing REST API submodule ("books-catalogue") to a new submodule under "examples" to separate it from the GraphQL implementation.
* Follow Gradle documentation to structure the project for multi-project builds.
## Test Coverage
* Aim for at least 80% test coverage for all components in SpringHarvest.
* Investigate strategies for testing abstract code components, considering the challenges posed by abstract code structures.
## Explore Criteria Search Components
* Learn how to use the criteria search components in the project.
* Implement a new entity domain under the "rest" example to practice using the search components.
## DevOps Setup
* Re-enable GitHub Actions after forking the repository.
* Investigate SonarCloud for reporting on code quality and code coverage.
* Explore options for conserving memory usage, such as determining where package assets are stored (e.g., MavenCentral, GitHub, Nexus) and considering pricing implications.

# Client Meeting 2 - Feb 11th, 2024
## Achieve 80% Test Coverage for Critical Functions
* Critical functions identified for testing.
* Emphasis on achieving 80% test coverage within the first semester.
* Testing strategies to be developed and implemented for both existing and new code.
## Modular API Structure for REST and GraphQL Components
* Separate REST and GraphQL components to maintain modularity.
* Avoid importing unnecessary dependencies to prevent memory bloat and vulnerability risks.
* Consideration for the organization of sub-modules to facilitate ease of development and maintenance.
## Flexibility and Experimentation
* Agile approach encouraged for task assignment and project organization.
* Flexibility granted for individual preferences in code organization.
* Experimentation with different structures and strategies encouraged for optimal implementation.
## Security Considerations
* No specific security testing requirements identified initially.
* Focus on component development rather than security features.
* Option to incorporate security features as needed based on project requirements.
## Clarity in Testing Strategies
* Clear understanding of testing requirements and strategies among team members.
* Collaboration on testing implementation to ensure comprehensive coverage.
* Emphasis on maintaining code quality and clarity for external developers using the repository.
## Iterative Refinement of Project Structure
* Continual refinement of project structure based on feedback and evolving requirements.
* Regular check-ins to review progress and address emerging issues or challenges.
* Iterative development approach to refine code organization and implementation strategies.

# Client Meeting 3 - Feb 25th, 2024
## Automated Documentation Generation
The system should support automated documentation generation for the API, allowing users to access comprehensive information about schemas, queries, mutations, and their purposes.
## Implementation of Testing Framework
A testing framework needs to be implemented to ensure the reliability and correctness of the codebase, including tests for GraphQL queries, mutations, and abstract modules.
## Test Coverage
The testing framework should provide sufficient test coverage to verify the functionality of GraphQL queries and mutations, including both successful responses and error handling.
## Abstract Module Testing
Thorough testing of abstract modules is necessary to ensure their functionality and reusability. Concrete implementations or subclasses should be created for effective testing.
## Query Optimization
Considerations should be made for optimizing queries, especially for complex queries. The system should handle complex queries efficiently, possibly through the use of native SQL queries where necessary.
## Code Refactoring
Refactoring may be needed to reduce duplication and improve code maintainability. Opportunities to reuse common code between modules and abstract repetitive tasks should be identified.
## Development of Search Component
The search component should be developed, possibly utilizing the search submodule to enable querying any entity by any attribute within the same request.
## DevOps Support
Consideration should be given to DevOps support for the project, ensuring smooth deployment and integration processes.
## Continuous Improvement
The team should strive for continuous improvement, addressing blockers promptly and seeking assistance when needed to overcome development challenges.
## Collaborative Environment
Foster a collaborative environment where team members can share progress, ask questions, and provide support to achieve project goals effectively.

# Client Meeting 4 - March 10th, 2024
## Integration with Testing Frameworks
* Integration with popular testing frameworks such as JUnit, TestNG, or Selenium.
* Compatibility with a wide range of testing tools.
## Test Case Management
* Comprehensive test case management capabilities, including creation, modification, and execution.
* Organization of test cases into suites and categories.
## Error Tracking and Reporting
## Resolve Authorization Errors for Repository Synchronization
* Address issues hindering the synchronization of repositories due to authorization errors.
* Ensure seamless access to repository data without encountering authentication hurdles.
## Implement Commit Discarding Mechanism
* Develop a feature allowing users to discard commits before initiating a pull request.
* Enable users to review and remove unnecessary commits to maintain code integrity and clarity.
## Address Access Denied Errors for Repository Features
* Investigate and rectify instances where users encounter "access denied" errors when accessing specific repository features such as "spring harvest."
* Ensure consistent access to all repository functionalities without encountering permission-related obstacles.
## Implement Filtering and Pagination for GraphQL Queries
* Integrate filtering and pagination functionality into GraphQL queries to enhance data retrieval efficiency.
* Allow users to specify search criteria and limit the amount of data returned, improving performance and reducing unnecessary data transfer.
## Resolve Access Control Issues for Pull Requests
* Address access control errors preventing users from opening pull requests due to insufficient permissions.
* Ensure that users with appropriate authorization can initiate pull requests without encountering access denied errors, thereby streamlining the development workflow.
## Enhance API Responses with Pageable Data Structures
* Improve API response handling by implementing pageable data structures to control the amount of data fetched.
* Utilize pageable responses to optimize performance, reduce resource usage, and enhance overall scalability of the application.