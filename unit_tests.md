- unit tests check one function on its own, function by function IN ISOLATION

PROBLEMATIC:
a test works only if someone runs it, HOW TO MAKE RUN ON EVERY PUSH, EVEN WHEN I FORGET?
---> U deliever the process of applying the tests to a server that works 24/24 and never forgets 
---> That's the heart of Continuous Intergation (CI)
WHAT IS CI? 
---> Just a server that runs checks on every change I push
FORMAL DEFINITION OF CI:
---> Martin Fowler's article: Continuous Integration is a software developement practice where each memeber of the team merges their changes into a codebase together with their colleagues changes at least daily, each of these integrations is verified by an automated build (including test)

- "Unit tests are part of the Continuous Integration process. They allow us to verify that individual functions or components behave as expected, independently of the rest of the application.

In a GitHub Actions workflow, whenever a developer pushes code or opens a pull request, we can automatically trigger unit tests.

If all tests pass, the pipeline proceeds to the next stages, such as building the Docker image or deploying the application. If a test fails, the workflow stops, preventing potentially buggy code from being integrated or deployed."