actions/github action name @action version
- actions here is a GITHUB account, the official one that publishes Github's own actions.

- COMMON ACTIONS:
      1. actions/checkout          ---> Copy ur repo onto the runner
      2. actions/setup-node        ---> Installs Node.js
      3. actions/setup-python      ---> Installs python 
      4. actions/cache             ---> Saves files between runs to speed them up 
      5. actions/upload-artifact   ---> Saves files from a run, such as trained model or report
      6. actions/download-artifact ---> Gets those files back, for example in another job   

- Rmq:  setup equivalent to install