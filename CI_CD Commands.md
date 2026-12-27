PROBLEMATIC:
a test works only if someone runs it, HOW TO MAKE RUN ON EVERY PUSH, EVEN WHEN I FORGET?
---> U deliever the process of applying the tests to a server that works 24/24 and never forgets 
---> That's the heart of Continuous Intergation (CI)
WHAT IS CI? 
---> Just a server that runs checks on every change I push
FORMAL DEFINITION OF CI:
---> Martin Fowler's article: Continuous Integration is a software developement practice where each memeber of the team merges their changes into a codebase together with their colleagues changes at least daily, each of these integrations is verified by an automated build (including test)

QUESTION: we need a server to run the tests, which one ? 
I don't have to set one up, the code lives in github, GitHub Actions provides GitHub-hosted runners, which are virtual machines running different operating systems. I don't need to provision or maintain my own server. I simply specify the operating system using runs-on, and GitHub provides the machine to execute my CI/CD jobs.