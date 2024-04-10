# Project Outline


# Team members and their current and future roles
| Member | Role |
|----------|----------|
| Perseverance Bakwa | Project Manager |
| Mohamed Moctar Diop | Lead Developer |
| Gilles Djawa | Lead Developer    |
| Aimen Mossa | Quality Assurance Manager |
| Jerry Nguyen  | Document Manager |


# Objectives
* Enable developers to quickly implement RESTful APIs with CRUD and criteria search functionality using minimal new code.
* Develop a structured testing framework with high code coverage out-of-the-box.
* Implement support for the GraphQL protocol.
* Generate code based solely on entity models.
* Improve existing search algorithms.
* Expand features of the testing framework.
* Enhance package management and open-source contributor processes.


# Expected architecture
## GraphQL
This is a major feature that will take multiple stages and time.
The project is currently using regular sql files. Our client would like the team to take the step to implement the database using GraphQL. GraphQL gives the advantages of declarative data fetching, single endpoint, flexibility and composition, etc.
## Testing
Since the project is forked from the original repository, there exists a [test](https://sonarcloud.io/summary/new_code?id=BillyBolton_springharvest) using SonarCloud that is currently failed due to the abstract-ness of the project. However, the quality of codes is still ensured as there are individual test folders for every component in the [component](https://github.com/SEG4510-Team-63/springharvest/tree/main/components) module, the [error](https://github.com/SEG4510-Team-63/springharvest/tree/main/errors) module, and the [books-catalogue](https://github.com/SEG4510-Team-63/springharvest/tree/main/examples/rest/books-catalogue) under the [example](https://github.com/SEG4510-Team-63/springharvest/tree/main/examples) module.
The goal is for every component in SpringHarvest to have at least 80% test coverage to give future users and contributors confidence in using the system.
## Search Engine
The original search engine is located at [here](https://github.com/SEG4510-Team-63/springharvest/tree/main/components/components-search). We need a way to use criteria search that allows domains to be searchable beyond one degree of separation, which is the current constraint. GraphQL might be a solution to this.

# Anticipated risks
Not yet determined
# Legal and social issues
Not yet dettermined
# Initial plans for first release