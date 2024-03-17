# Client emeting 1 - Jan 28th, 2024
- First question is about how members were not able to run the application using docker. Billy suggested that the new update of docker has a breaking change with spring boots ability to spin up Docker and composers automatically => need to run the database behind the scene before starting everything.
- Billy then moved on to show how to fix it: navigate to the docker compose file using the terminal => run "docker compose up" => the postgres database that the application is using should be spun up.
- Started sharing screen since the team still can't access UI after the same steps => reason is API has been spun up => proceed to spin up API.
- 2 steps: 
	spin up the docker in compose file
	spin up API with bootRun
- When do bootRun command in the terminal, one needs to specify the sub-module that is being looked at since the project has a lot of folders.
- Early start to graphQL would help since it is a big step.
- Continuous integration when coding the graphQL depends on how the pckages are set up.
- Where to start with API. Under example foler, create a rest section and a graph section so that they don't interfere => understand what graphQL does. Then build up from there, find what can be reused, what will graphQL work better at then RestAPI.
- Walkthrough the current test model of the project.
- Walkthrough what GitHub action is.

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
