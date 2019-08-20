Please ensure you checkout to the `dev` branch of the current phase and complete your work on that branch.

## Command Line way to contribute
If you prefer using the command line interface or would like to learn how to use it for the repos (credit to [Levi](https://github.com/Levi-Lesches) for this):  

**Setup:**
1. Fork the repo
2. Clone the original
3. Run `git remote set-url --push origin <URL to FORK>` -- this will set your push location as your fork version

**Then to use it:**
1. Run `git pull` -- this updates from the main repo
2. Make your changes
3. Run `git push` -- this updates your fork only
4. When ready, create a pull request from your fork, back to the main repo

These git commands can be run from any command line interface and may make it easier to maintain an up to date version of the main repo locally.

## IDE way to contribute
Alternatively, you can use an IDE such as PyCharm or VSCode to maintain remote repositories:  

1. Fork the repo - this will create a copy in your own github account
2. From your own forked version, clone it to your preferred IDE.
3. Make your edits and commit them to your own forked version.
4. Make a pull request to merge your forked branch to the same branch in the team repo. 

**Note:** Please ensure you submit a pull request to the correct branch. Do not submit pull requests for the `master`. Pull requests to the `master` will not be approved to maintain the project integrity.

**PyCharm tip:** To create a pull request directly from PyCharm - go to VCS > Git > Create Pull Request. 

Base Fork = the branch you want to send your changes to  
Base Branch = where the changes are coming from

![PR entry box in PyCharm](https://user-images.githubusercontent.com/33596084/63223180-8c5c3e00-c1a9-11e9-8bb6-3d238f9fe7e3.PNG)