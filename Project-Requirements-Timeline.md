# Initial Requirements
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
