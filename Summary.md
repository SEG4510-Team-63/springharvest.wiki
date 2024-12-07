# How each member contributed
| Member | Contribution |
|----------|----------|
| Perseverance Bakwa | Project Manager |
| Mohamed Moctar Diop | Lead Developer |
| Gilles Djawa | Lead Developer    |
| Aimen Mossa | Quality Assurance Manager |
| Jerry Nguyen  | Document Manager |
# Issues
## Issues have had
* Understanding the project and its concepts
* Issues understanding the requirements
* Difficulty understanding the technologies used in the project
* Initial inability to run existing tests
* Understanding the logic behind existing abstract Spring harvest components
* Understanding the current CI/CD workflow
* Understanding project requirements regarding the GraphQL API, particularly search functionality
* Implementing the algorithm to transition from a map to a specification
* Understanding how modular architecture works in Java
## Issues have resolved
* Implemented complex queries, mutations, and subscriptions in the GraphQL API
* Set up the structure of the GraphQL API
* Added logic to implement Operators and GraphQL expressions on the server side
* Gained understanding of modular architecture in Java
* Understood the logic behind existing abstract Spring harvest components
* Resolved issues related to GraphQL API requirements
* Achieved thorough understanding of the project and its components
* Successfully ran tests and wrote additional tests for comprehensive coverage
# Time Contribution
| Member | Time Contribution |
|----------|----------|
| Perseverance Bakwa | Initial Project Setup and understanding - 10 hours <br> Learning Spring boot, new Technologies and concepts - 35 hours <br> Organizing meetings - 5 hours <br> Devlopping a Java GraphQL demo for learning purposes - 6 hours <br> Adding Entity for search purposes - 5 hours  |
| Mohamed Moctar Diop | Initial Project Setup and understanding - 10 hours <br> First learning Spring Java, REST, GraphQL, JPA, Docker, lombok... - 20 hours <br> Building a Java GraphQL simple demo - 5 hours <br> Building a Java GraphQL more complex demo - 5 hours <br> Developing books-catalogue example with GraphQL - 50 hours <br> Documenting and commenting the code - 5 hours |
| Gilles Djawa |  Initial Project Setup and understanding - 5 hours <br> Learning Spring boot, gradle SDL, Java versioning, JPA annotation, lombock annotations, PostgreSQL for Docker, liquibase, GraphQL - 30 hours <br> Learning how to set up a repository for open-sourcing - 10 hours <br> Building a spring harvest GrahQL clone to apply freshly learned concepts - 10 hours <br> Implementing GraphQL books-Catalogue example API + GraphQL schema for handling complex search queries + Creation of filter expression builder - 70 hours |
| Aimen Mossa | Initial Project Setup and understanding - 5 hours <br> Learning the new technologies used in the project ,tools and concepts - 35 hours <br> Meetings with the client and the team - 7 hours <br> Fix issues with existing code, tests and implementation - 10 hours <br> Writing tests (tests are in the springharvest-rest-testing repository) - 20 hours <br>   |
| Jerry Nguyen  | Initial Project Setup and understanding - 5 hours <br> Learning new Technologies, Tools, and Concepts - 20 hours <br> Developing and Testing - 35 hours <br> Generating Documentation - 10 hours <br> Updating GitHub Wiki - 5 hours |
#  Documents
Here is the link to all of our meeting transcripts:
https://drive.google.com/drive/folders/1L16znplLtBKLDoc57JlO_84gril67aoP?usp=drive_link

Please contact tnguy316@uottawa.ca if you cannot access the documents.
# Achievement
In our current project, we've overcome several challenges, making significant progress toward our goals. The main challenge is to learn and apply parallelly new technologies like Spring Java, REST, GraphQL, JPA, and Docker. Specifically, we've successfully developed and implemented GraphQL, allowing us to interact with the database through queries. Additionally, we've improved our query capabilities by creating a more advanced algorithm to support complex queries, including the integration of operation expressions for filtering. Our focus on quality is evident in achieving a 70% test coverage, ensuring the reliability of our solutions. Through teamwork and practical problem-solving, we're steadily advancing the project towards success.

# Important Notes
* Given the size of the opensource project, the code we've commented on so far is mainly code written by our team. In particular, everything related to GraphQL, i.e. all GraphQL controllers, all GraphQL schemas in consumers/examples/books-catalog and the "component-expressions" component code in producers/components.

# Plans for the second semester
In the next steps of our development process, we plan to abstract the underlying logic to ensure reusability across various components. This abstraction will facilitate easier integration into different parts of the system and streamline future development efforts. Additionally, we aim to implement comprehensive testing for these abstract components to ensure robustness and reliability. Furthermore, as we progress, we intend to expand our support beyond the current persistence API, accommodating other APIs to enhance flexibility and adaptability within our system architecture. Furthermore, the team is also aiming for at least 80% test coverage in the next semester.

# Fall 2024 - Second semester
| Member | Contribution |
|----------|----------|
| Perseverance Bakwa | Project Manager, Documentation |
| Mohamed Moctar Diop | Lead Developer |
| Gilles Djawa | Lead Developer    |
| Aimen Mossa | Quality Assurance Manager |
| Jerry Nguyen  | Document Manager, Quality Assurance  |

# What did we do this semester?
* We completely abstracted the backend logic, making Springharvest for GraphQL independent of the models or UI it's integrated with.
* Added support for all major SQL databases (PostgreSQL, MySQL, T-SQL, Oracle, etc.). So Springharvest for GraphQL is also SQL database independent.
* Enhanced the complexity of search queries that can be performed, eliminating the need for SQL stored procedures for developers using Springharvest.
* Introduced support for SQL aggregates (average, sum, max, min, group by) and **join operations** directly in GraphQL. Please refer to [the api documentation](https://github.com/SEG4510-Team-63/springharvest/wiki/GraphQL-API-documentation) for examples. 
* Implemented logic to ensure that fields selected in GraphQL queries correspond directly to fields selected in the SQL statement, optimizing data transfer and reducing unnecessary fetches.
* **Transitioned from JPA specifications to Typed Queries and Criteria API** to translate GraphQL queries into SQL queries. JPA specifications do not support selecting specific entity fields, **prompting us to rebuild our logic from scratch from what we did in the winter** (We basically started over) to leverage Typed Queries and Criteria API.
* Added support for SQL's DISTINCT clause directly in GraphQL, which can be used for normal searches, aggregate queries, grouping, and count operations.
* Developed comprehensive tests for all abstract logic.
* Implemented tests for the existing REST code that came with the repository.
* Considerably improved the execution speed of the API by:
  * Optimizing SQL query generation and execution paths to reduce latency.
  * Reducing over-fetching by selecting only the necessary fields.
  * Parallelizing independent operations wherever possible to minimize response time.

# Issues
## Issues we have had
* Merge conflicts, this might be delayed due to unresolved merge conflicts from earlier repository updates.
* The application builds successfully, but errors occured during code pushes.
* Aggregate queries return JSON objects instead of the initial entity, which might complicate data handling.
* Aggregate logic is separate from join logic to avoid complexity, limiting combined functionality.
* Current support includes only right, left, and inner joins. Full and cross joins are available in native SQL but not in type queries.
* Complex filters and joins across multiple entities require further optimization.
* Count Query Limitations: Pagination requires running separate count queries, leading to inefficiencies.
* "Select count distinct" functionality is unsupported across some databases (e.g., T-SQL, Oracle), limiting its use.
* Faceted Search Complexity: Filters span multiple entities, increasing the complexity of query building and management.
* Time Constraints: The native query builder may not be completed before the semester's end.
* Database Constraints: Differences in database capabilities (e.g., PostgreSQL, MySQL, Oracle) complicate features like "count distinct."

## Issues we have solved
* GraphQL Joins Implementation:
   * Added support for right, left, and inner joins, allowing developers to specify join types or default to inner joins.
   * Demonstrated successful join operations, such as fetching books based on an author's pet name.
* Aggregate Queries:
   * Successfully implemented aggregate queries (e.g., average, min, max) to cover functionalities similar to SQL, even though they return JSON objects instead of initial entities.
   * Separated aggregate logic from join logic to simplify operations and maintain flexibility.
* Field Variables in GraphQL:
   * Enabled field variables for operations on backend fields, providing additional flexibility and functionality.
* Basic Filtering in Count Queries:
   * Implemented filtering capabilities for count queries, addressing scenarios where filtering applies across multiple entities.
   * Resolved joining logic for count queries, though inefficiencies in "count distinct" persist.
* PostgresQL and MySQL Compatibility:
   * Adapted features to work with databases like PostgreSQL and MySQL while avoiding unsupported operations (e.g., "select count distinct") in other databases.

* Documentation and Standards
   * Commenting and Formatting Standards:
      * Added in-line comments to explain logic and database constraints (e.g., why multiple fields cannot be passed to count queries).
      * Began drafting markdown documentation to detail query structures and formats for future developers. 
   * Maintained Rigorous Naming Conventions:
      * Ensured consistent function naming and query structure, making future tasks like code generation easier.  
* Client Feedback and Adaptations
* Alignment with Client Use Cases:
   * Successfully tailored query features and filtering logic to align with complex client requirements, such as faceted searches across entities.
   * Created efficient mechanisms to track entity states and manage filters based on candidate workflows.

# Time Contribution 2nd semester
| Member | Time Contribution |
|----------|----------|
| Perseverance Bakwa | Meetings - 4+ hours  <br> Organizing meetings - 5 hours <br> Meeting summaries and wiki documentation - 10 hours <br>  |
| Mohamed Moctar Diop | In-code documentation for JpaSpecificationBuilder, AbstractSpecificationCrudService, IGraphQLCrudControlle, AbstractGraphQLCrudController - 10 hours <br> Learning JPA Entities mapping into DTOs - 20 hours <br> Starting GenericEntityMapper implementation - 10 hours <br> In-code error fixing and testing for GenericEntityMapper - 10 hours <br> Meetings - 5+ hours|
| Gilles Djawa | Meetings with the client and the team - 7 hours <br> Implementing The TypedQueryBuilder to overcome the limitations of the JpaSpecificationBuilder - 100+ hours <br> Implement the abstract components logic to make the library reusable with any Spring application - 50+ hours <br> Fixing bugs related to tests not working - 20 Hours <br> Fixing EntityMapper implementation - 5 Hours <br> Write and fix GraphQL and Rest Apis test cases - 30+ Hours <br> Upgrading the graphQL schema - 4 Hours  <br> Fixing the CI/CD pipeline - 10 Hours <br> Project and Api documentation - 5 Hours
| Aimen Mossa | Initial Project Setup and understanding - 5 hours <br> Learning the new technologies used in the project ,tools and concepts - 35 hours <br> Meetings with the client and the team - 7 hours <br> Fix issues with existing code, tests and implementation - 10 hours <br> Writing tests (tests are in the springharvest-rest-testing repository) - 20 hours <br>   |
| Jerry Nguyen  | Inital testing set up - 5 hours <br/> Learning and installing necessary testing tools - 7 hours <br/> Develop GraphQL test cases - 35 hours |



