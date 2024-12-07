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
* We have added support for search queries using embedded entities. For example, you can now search for books based on the name of the author's pet. This functionality supports unlimited levels of embedding, allowing queries to work seamlessly even with deeply nested entities, such as seven or more levels. (We take great pride in this achievement, as it, along with the ability to select specific fields in SQL, forms the cornerstone of our project).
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
* Integrated the [CI/CD pipeline](https://github.com/SEG4510-Team-63/springharvest/actions/runs/12152521207) (the mentioned failure is due to the absence of token allowing us to push code to the client's main repo) to our project to make sure all the tests pass and that our code also passes the SonarCloud quality gate. The tests results and quality gate results of our code can be visualized [here](https://sonarcloud.io/summary/new_code?id=SEG4510-Team-63_springharvest&pullRequest=35). 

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
   * Resolved joining logic for count queries.
* T-SQL database Compatibility:
   * Adapted features to work with all databases while avoiding unsupported operations such as fields concatenation (It allows to perform SQL count operation on multiple fields at the same time.) not supported in some databases (e.g T-SQL, Oracle). We allow to perform count on 1 single field per query which is supported by all databases.
* N-level search problem:
   * We can now perform searches on an entity using any other entity embedded within it, regardless of the level of embedding. For example, it is possible to fetch orders based on a customer's address's geolocation (four levels of embedding (order, customer, address, geo-location)).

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

