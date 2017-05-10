The primary type of testing for our web application will be manual testing. With our team having no prior experience using automation testing tools for web applications, we agreed that with the short time span of the project, it might take too much time to learn the automation tools rather than developing the actual application. Although manual testing can be tedious, the smaller scale of our web application will help alleviate some of the scalability issues that manual testing can generate. 

# Verification Process
For our application, our code repository will consist of three primary branches: an individual branch that each developer will have, a test branch, and a production branch. Our testing and build process will incorporate these branches in the following manner:
  - All primary development will be done on the local branch of each developer
  - When a developer has completed a feature or is ready to push a change, it will first be pushed to the test branch
  - Before pushing to the test branch, that developer must run all tests for the features/pages that they changed (tests are specified below)
  - If a test does not pass, that developer may not push to the test branch and must refactor their code until it passes all of the tests
  - Once the developer has confirmed that all of the tests run on their branch, they may push to the test branch
  - After pushing to the test branch, the developer must inform both Albert and Thomas that they have pushed to test branch
  - Albert and Thomas will then re-run the manual tests to ensure that they are working in addition to other integration tests depending on what code was pushed
  - If the code does not pass all of the tests, Albert or Thomas will rollback the test branch to before the push and the developer must refactor their code again
  - Once the code does pass all tests, Albert or Thomas will merge and push the test branch to the production branch

## Test Types
For each requirement, tests will be marked under one of these categories:

**Integration Test:**
Requirements marked with this test will be tested to ensure that that they work with other features within the application (e.g. creating a new chore list updates the list of chores available for chore cards).

**Manual Unit Test:**
Requirements marked with this test will be tested to ensure that they meet all of the requirements and that the feature works on the specific page that it is on.

**UI/UX Test:**
Requirements marked with this test will ensure that things such as visual looks and aesthetics match with the design requirements.

# Testing Steps
The following tables include the basic test steps for each feature or page for our application

## Landing Page
| Requirement | Tests Required                                                                      |
|:-------------|:-----------------------------------------------------------------------------------|
|Explains what this web application does and key features of the application and includes a summary of the problem statement and mission statement | UI/UX Test  <ul><li>Confirm that a description of Choreless exists on the page</li> <li>Confirm that the description covers both the mission statement and problem statement</li><li>Confirm that it meets style guidelines</li>|