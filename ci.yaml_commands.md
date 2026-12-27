1. name: <Name of the Workflow> --> Top first setting : It displays the name of the workflow. It's a label for humans and does not affect what the workflow does 
--> It becomes useful when I have several workflow, because I can tell thel apart at glance

2. on: 
---> on = online, It says when the workflow runs,
example:

on:
  push: (2 indentations)
    branches: main

---> THE WORKFLOW RUNS ON A PUSH TO THE MAIN BRANCH : It's called an EVENT: The thing that starts a workflow   

3. jobs:
---> jobs is a group of steps that runs together on one computer, and a workflow can have multiple jobs running side by side
Example:

jobs:
  test: (the job)
    runs-on: ubuntu-latest (the runner provided by github, stops when the work stops )
    steps: (starts the job's to do list, run top to bottom in order), the runner starts without any code, so the first step is to get the code --->
      - name: Get the code
        uses: actions/checkout@v6 --> copy the the repo onto the runner, @v6 is the version of the action

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with: (with: passes inputs (settings) to the action called by uses:. They work like the arguments of a function.)

          node-version: 22   (In Python terms, that would be like setup_node(node_version=22).)
      (for now, we put the code onto the runner + the node setup)

      - name: Run the tests
        run: node --test    


WHAT IS AN ACTION??
---> An action is a reusable, prepackaged piece of code that does one common task in a workflow. Instead of writing the commands yourself, you call it with uses:, a bit like importing a library function in Python.   

--->actions/checkout@v6 breaks down like this:
Part	Meaning
actions	The GitHub account that owns it (here, GitHub's official one)
checkout	The repository containing the action's code
v6	The version to use

--->What it : the runner is a fresh machine that doesn't have your files. Checkout fetches your repo into the runner's working folder, at the commit that triggered the workflow.

WHAT IS RUN ??
---> run is a keyword in the workflow file that tells GitHub: "execute this command in the runner's terminal."

---> whatever comes after run: is a shell command, the same thing you would type in a terminal. The runner types it for you.

Clean example:
<!-- This is a comment -->
<!-- Setting Workflow name -->
<!-- Spaces are fine in name: -->
name: node example ci
<!-- when to trigger the workflow: the workflow runs when we push code to the main branch --> 
  on:  
    push:
      branches: main

jobs:
  test:
    runs-on: ubuntu-latest <!-- setting the github's runner that will execute the workflow and stops -->
    steps:
      -name: Get the Code <!-- fetch the all the repo onto the ubuntu runner --> 
       uses: actions/checkout branch(version-optional)
      
      <!-- installing node with version 22 github action for node in -->
      -name: node setup 
       uses: actions/setup-node@7
       with:
         node-version: 22 

      <!-- running tests that exist already in the runner, also node is installed there, so the runner understands the node--tests command. (it will run in in its shell terminal) -->

      -name: run test units
       run: node--tests


Clean Example:

name: CI node example
runs-on: ubuntu-latest
on:
    push:
      branches:main 
<!--Here, u should put that before the jobs, because all the workflow will be triggered when the code is pushed to main branch -->

jobs:
  test:
    -name: Get the code
     uses: actions/checkout@v7 <!--All the code in the repo will be copied onto the runner -->

    -name: Install Node
     uses: actions/node-setup@v7

    -name: Run unit tests
     run: node--tests  
    

          
      
   





