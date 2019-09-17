## How to submit your assignment with git and GitHub with commandline

1. [Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) if you don't have it already, also make sure you've register a [Github](https://github.com/) account;
2. Delete previous `cv-assignment` repository(repo) of assignment on Github;
3. Archive or delete the cloned codebase from your local so you can start fresh;
4. **Fork** the `cv-assignment` repo from our [official Github](https://github.com/nzittraining/cv-assignment) address;
5. **Clone** the `cv-assignment` repo you just forked to your local;
6. Open command Prompt terminal, navigate to the root directory of repo you just cloned. If you don't know the command on Windows, you can read [this](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands);
7. Checkout the current lesson branch: e.g. `git checkout lesson-3`;
8. Make sure you already on the right branch by execute `git branch` to get your current branch name;
9. In terminal run `npm install`, then run `npm start`. Now the browser should open automatically and display your website;
10. After you finish your job, to stage all your changes: `git add .`;
11. Commit all staged changes: `git commit -m <your_message>`. It would be good if you can follow industry [commit message conventions](https://www.conventionalcommits.org/en/v1.0.0-beta.4/);
12. Now use `git push` to push your changes to your Github remote branch;
13. Go to Github, find `branch` dropdown list on left-top conner, switch to the lesson branch then click `New pull request`. Make sure the pull request is from your repo/lesson branch to nzittraining/lesson branch;

___
## Reference
- [A Video Git Tutorial for Beginners: Command-Line Fundamentals](https://www.youtube.com/watch?v=HVsySz-h9r4)
- [git - the simple guide](https://rogerdudler.github.io/git-guide/)
- [GitHub Desktop 2.0 -- Easy Mode Version Control](https://www.youtube.com/watch?v=S7f8qJscmRE)
