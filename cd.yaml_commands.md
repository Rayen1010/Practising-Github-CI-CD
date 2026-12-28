STEPS:
1. in the repository settings under Github pages, switch the setting called: SOURCE
(originally: Source: Deploy from a branch main ----> now: Github actions)

---> NOW PAGES PUBLISH ONLY WHAT A WORKFLOW HANDS IT

<!-- Jobs normally run at the same time-->

2. Creating a deploy job (CD) on top of  the ci.yaml file (will be named now ci_cd.yaml file)

jobs:
  deploy:
    needs: test 
    <!--It means wait for the test job and only run when the tests pass -->
    <!--the position of lines inside a job don't matter, because YAML IGNORES THE ORDER OF  KEYS INSIDE A JOB -- >
    
    runs-on: ubuntu-latest 
    permissions:
      contents: read
      pages: write
      id-token: write

<!--The permissions let the job read the code and write to pages -- > 

<!--The ID token write line lets the job get a token from github that says which branch it's running from. So PAGES CAN CHECK THAT THIS WORKFLOW IS ALLOWED TO DEPLOY  -->
    
    environment:
      name: github-pages
      url: <exml: ... steps.deployment.output.pages_url>
<!--The environment line says which place it deploys to: normally github pages (u get github url) -->    

    steps:
      -name: Get the code
       uses: actions/checkout@v6
<!-- we need to copy the code into the deloy runner, because its a new runner that does not contains anything-->
      
      -name: Keep only the website
       run: 
         mkdir public 
         cp <the files the visitors need into the public directory inside the runner, the test files stay behind since no visitor needs them>

      -name: Upload the webside  
       uses: actions/upload-pages-artifact@v5 
       with:
         path: public

<!--What it does: it packs your website folder into a single archive and uploads           it to GitHub's storage, attached to this workflow run. That saved package is called an artifact.

WHY DO WE NEED UPLOAD STEP?
the public exists only on the runner, which is deleted when the job ends.
Github pages can't read files from the runner, so I should first hand them to github pages as an artifact, in the FORMAT PAGES EXPECT

with: passes a setting to the action, and path: public is that setting. It tells the upload action which folder to package (all the paths are in the runner directory)  --> 

      -name: Deploy to github pages
       id: deployment 
       uses: action/deploy-pages@v5

 <!--the last step: deploy to github pages, publishes it and hands back the site's link in its outputs 
     id: deployment : the ID of the step.
     Why do we need it?
     The main purpose is to reference the step later in the workflow, particularly to access its outputs.

     Here's what happens:
     1. GitHub executes the deployment step.
     2. The step produces an output, such as page_url.
     3. The next step (or previous) accesses that output using:
   
     ${{ steps.deployment.outputs.page_url }}
        - steps: refers to workflow steps.
        - deployment: the ID of the step.
        - outputs: accesses its outputs.
        - page_url: the specific output.
    Is id mandatory?
    No! You only need it when you want to reference that step elsewhere.-- >      

------------------------------------------------------------------------------------------
what the runner contains:

/home/runner/work/my-repo/my-repo/   ← working folder (you start here)
├── index.html
├── style.css
├── math.test.js
└── public/                          ← path: public
    ├── index.html
    └── style.css
             
    
