For our system, we primarily focused on two forms of testing:
1. Automated unit tests with Jest
2. Manual smoke testing

### Unit Testing

**Jest** is a JavaScript testing framework that allows you to quickly write unit tests. It provides many ways to make assertions to compare expected output with actual output and we mostly use it for testing our helper functions. Furthermore, Jest can be set to run automatically everytime: (1) The local development server is hot reloaded; (2) Code is committed and the test is run in a pre-commit hook; (3) Code is pushed to GitHub and the `build-deploy.yml` file triggers GitHub actions to test any Jest tests.

The test cases that we wrote were not meant to cover every single edge case but rather to give us confidence that our helper functions are working as intended. We've also used CS2103T testing heuristics to guide how we wrote our test cases. Notable heuristics are:
1. Each Valid Input at Least Once in a Positive Test Case
2. No More Than One Invalid Input In A Test Case
3. Conducting Both Positive and Negative Testing

We decided to unit test the helper functions as they are where there is the most code complexity. We use our helper functions to process values to make HTTP requests, parse CSV data, assess authorization, convert dates, and more. As such, we decided it was important for us to focus on these helper functions so that when moving onto manual UI testing and smoke testing, it makes it significantly easier to debug.

### Manual smoke and testing

After implementing features, we test them out to ensure they are functional before pushing and deploying the code. As the features often have UI components interacting with local state as well as a remote source of data where it has to be asynchronously synced, conducting smoke tests to test integration between components is definitely essential to ensure that the features are working as intended.

Some of the tools that we used to conduct smoke tests are:
- `Chrome DevTools` by observing requests and responses in the network tab. We also used the `copy as cURL` network tab feature so that we could easily convey with one another the exact request that resulted in the error we were facing.
- `Mokku` to mock data. This is useful when either the API is not ready or the current data in the database is not appropriate to test the UI and local state in a certain way. 

We did not create a separate list just for smoke testing but rather we referenced our feature/user story list and used that to test various use cases for implemented features.