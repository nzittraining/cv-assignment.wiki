## Basic of Git in interview
* A version control tool --- practice of coding needs flexibility to go back to one status of codes, and let teams work in parallel.
* We are using **Git Flow** in industry --- a good practice when collaboration during different developers. [A simple Chinese tutorial of git and gitflow](http://www.ruanyifeng.com/blog/2015/12/git-workflow.html). This is why we create the pull request to merge our own working branch to master branch.

## How to submit your assignment
0. Install git and register [Github](https://github.com/) account;
1. Delete previous `cv-assignment` repository(repo) of assignment on Github;
2. **Fork** the `cv-assignment` repo from our [official Github](https://github.com/nzittraining/cv-assignment) address;
3. **Clone** the `cv-assignment` repo you just forked to your computer folder;
4. Open command Prompt terminal, navigate to the root directory of repo you just cloned. If you don't know the command on Windows, you can read [this](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands);
5. Create a local lesson branch and track to your remote one like this: `git checkout -b lesson-3 origin/lesson-3`;
6. In terminal run `npm install`, then run `npm start`. Now the browser should open automatically and display your website;
7. After you finish your job, to stage all your changes: `git add .`;
8. Commit all staged changes: `git commit -m <your_message>`. Actually, we have [commit message conventions](https://www.conventionalcommits.org/en/v1.0.0-beta.4/) in industry;
9. Now use `git push` to push your changes to your Github remote branch;
10. Go to Github, find `branch` dropdown list on left-top conner, switch to the lesson branch then click `New pull request`. Make sure the pr is from your repo/lesson branch to nzittraining/lesson branch