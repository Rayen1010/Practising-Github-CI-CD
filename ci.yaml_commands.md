1. name: <Name of the Workflow> --> Top first setting : It displays the name of the workflow. It's a label for humans and does not affect what the workflow does 
--> It becomes useful when I have several workflow, because I can tell thel apart at glance

2. on: 
---> on = onligne, It says when the workflow runs,
example:

on:
  push: (2 indentations)
    branches: main

---> THE WORKFLOW RUNS ON A PUSH TO THE MAIN BRANCH : It's called an EVENT: The thing that starts a workflow   

3. jobs:
---> jobs is a group of steps that runs together on one computer, and a workflow can have multiple jobs running side by side