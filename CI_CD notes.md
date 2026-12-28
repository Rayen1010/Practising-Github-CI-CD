Continuous Integration: CI (the check)
------------------------------------------------------------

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


Continuous Deplyoment: CD (handles the publish/shipping)
------------------------------------------------------------
- CI finds the bugs, but never stops them
- It's the shipping phase !
- Problematic: how to make sure only code that passed through the CI goes live ?
- Problem: without CD, the product publishes wherever goes into the main branch, weherever the test say 
---> The check and the publish are TWO SEPERATE THINGS, running side by side and NOTHING CONNECTS THEM 

Solution: ---> taking publishing away from github pages (it's a free website hosting. It takes files from repo and publishes them as a website, at an address like [https://](https://<username>.github.io/<repo-name>/))

and give it to the workflow which knows what the tests say 

WHEN WE PUBLISH? WHAT IS CONTINUOUS DEPLOYEMENT REALLY?
---> The site/product goes live from the second job that only runs when the tests pass. That's Continuous Deployement


Continuous Delievry: 
---------------------------------------------------------------

It's basically Continuous Deployment but choosing when 
so the difference is:

CD        ---> the changes go live at anytime
CDelievry ---> the changes go live at a chosen time by the developer






                 


