Part 2 is done: A red push never reaches the live site, but it still lands on main in the code everyone shares


PROBLEMATIC: HOW TO KEEP BROKEN CODE OFF MAIN
----------------------------------------------
What happens when you push directly to main?
Imagine your workflow:
on:
  push:
    branches:
      - main


You push code to main, and GitHub Actions starts running your tests.
Developer pushes code to main

Red
Tests fail

Deployment blocked

Live site unchanged

But here's the catch:

---> EVEN IF THE TESTS FAIL, THE CODE WAS ALREADY PUSHED TO MAIN.

GITHUB ACTION DETECTS THE PROBLEM AFTER THE PUSH the push. IT DOESN't AUTOMATICALLY UNDO THE COMMITS.


SOLUTION: KEEPING BROKEN CODE OFF MAIN USING PULL REQUEST/REQUIRED CHECK
--------------------------------------------

1. WHAT IS A PULL REQUEST?:
It makes a change wait in the door 
It's a GITHUB PAGE that holds a dev's changes until someone merges it (request approved)

2. WHAT IS A REQUIRED CHECK?:
Keeps that door shut until the tests are green


PULL REQUEST: 
---------------------------------------------
1. dev1 puts the changes in his own branch and OPENS A PULL REQUEST: A request to merge his branch into main, before merging, others can see the change in the pull request and talk about it first 

2. HOW DO WE TEST DEV1 PULL REQUEST?
---> 

- The workflow needs a SECOND EVENT
So far, it starts only on a push to main, which checks a change after it 

- The pull request event runs the workflow when A PULL REQUEST IS OPENED OR UPDATED, so it CHECKS THE CHANGE BEFORE IT REACHES THE MAIN BRANCH

---> CHANGE ON:
on:
  push:
    branches: [main]
  pull_request: 
<!-- the pull request u wanna merge into the main branch -->
    branches: [main]

<!--branches: [main] under pull_request refers to the target branch, not the branch where you are working. -->    

PROBLEM:
- Deploy should not run on a full request because it did not reach main yet !

SOLUTION:
- add a CONDITION in the deploy job:
deploy:
  needs: test
  if: github.event_name == 'push'

- Rmq: with this condition, when the event is pull_request, only the test job will work , not the deploy job 


REQUIRED CHECK:
----------------------------------------------
PROBLEMATIC:
- a pull request alone is only a polite request. A dev could still push straight to main 

SOLUTION: Required Check

- STATUS CHECK: 
the result git shows on a pull request:
1. a green check: tests pass 
2. red cross: tests did not pass 

---->
IN THE REPO SETTINGS, ADD RULES FOR MAIN:

- Branch protecting rule:
 
1. Require a pull request before merging 
2. Require status check before merging with the test jobs check as the REQUIRED checks
    



