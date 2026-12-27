- unit tests check one function on its own, function by function IN ISOLATION

PROBLEMATIC:
a test works only if someone runs it, HOW TO MAKE RUN ON EVERY PUSH, EVEN WHEN I FORGET?
---> U deliever the process of applying the tests to a server that works 24/24 and never forgets 

- "Unit tests are part of the Continuous Integration process. They allow us to verify that individual functions or components behave as expected, independently of the rest of the application.

In a GitHub Actions workflow, whenever a developer pushes code or opens a pull request, we can automatically trigger unit tests.

If all tests pass, the pipeline proceeds to the next stages, such as building the Docker image or deploying the application. If a test fails, the workflow stops, preventing potentially buggy code from being integrated or deployed."