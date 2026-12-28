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

HOW??
---> first, the ci.yaml file:
0. WHAT IS YAML ?
---> Just settings/instructions written in lines of names and values, and the indenting says what belongs inside what
---> EACH YAML FILE is a GITHUB WORKFLOW, Each YAML file in .github/workflows/ defines a separate workflow.
---> ! THE GITHUB WORKFLOWS ARE EXECUTED USING GITHUB ACTIONS 

1. creating a file in the repo called ci.yaml
   - Inside that file:
        - Describe the work I want Github to automate:
            1. Set up Python environment
            2. Install dependencies
            3. Run unit tests 
            4. Build the application            

2. Essentially, write downn the instructions, I don't need to execute them myself:
- When I push changes:
      1. Github receives the new code and the ci.yaml configuration
      2. Github Actions detectes the configured event (push)
      3. Github reads the workflow instructions.
      4. Github assigns the work to an available runner (virtual machines)
      5. the runner executes the sepecified JOBS and STEPS

3. What does mean: I hand my work to github's machines? 
      - It means delegating the execution of the tasks written in the workflow (ci.yaml) to Github's infrastructure
      - I don't need to:
           1. Rent a server
           2. Install Ubuntu on my own machine
           3. Keep a server running 
           4. Manually execute the tests after each push 
---> Github provides the execution environement 

4. Rmq: who pays?
---> it's free in github !

5. Every workflow works like this:
- On an event, it runs jobs, and each job GETS A FRESH RUNNER

- Each step uses an action someone wrote, or runs a command 
(uses, run)

                 


