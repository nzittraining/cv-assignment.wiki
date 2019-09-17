## How to submit your assignment
0. [Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) if you don't have it already, also make sure you've register a [Github](https://github.com/) account;
1. Delete previous `cv-assignment` repository(repo) of assignment on Github;
2. Archive or delete the cloned codebase from your local so you can start fresh.
3. **Fork** the `cv-assignment` repo from our [official Github](https://github.com/nzittraining/cv-assignment) address;
4. **Clone** the `cv-assignment` repo you just forked to your local;
4. Open command Prompt terminal, navigate to the root directory of repo you just cloned. If you don't know the command on Windows, you can read [this](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands);
5. Checkout the current lesson branch: e.g. `git checkout lesson-3`
6. In terminal run `npm install`, then run `npm start`. Now the browser should open automatically and display your website;
7. After you finish your job, to stage all your changes: `git add .`;
8. Commit all staged changes: `git commit -m <your_message>`. It would be good if you can follow industry [commit message conventions](https://www.conventionalcommits.org/en/v1.0.0-beta.4/);
9. Now use `git push` to push your changes to your Github remote branch;
10. Go to Github, find `branch` dropdown list on left-top conner, switch to the lesson branch then click `New pull request`. Make sure the pull request is from your repo/lesson branch to nzittraining/lesson branch