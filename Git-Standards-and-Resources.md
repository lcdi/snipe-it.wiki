## Using Git
Git is a tool that allows programmers to write code independently and push it to a central repository where other members can pull the changes down.  It helps with version control so you can go back to a certain point as you made changes, and it is a tool used largely in the industry today.

Resources:
 - [short video basics](https://www.youtube.com/watch?v=hwP7WQkmECE)
 - [in-depth documentation](https://git-scm.com/doc)
 - [interactive lessons](https://learngitbranching.js.org/)
 - [git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)
 - [github site](https://github.com/)

A few key commands:
 - ```git clone <GitHub URL or other repository address here``` Copies all the files to your device and creates a git repo there.
 - ```git pull``` Pulls down all the recent changes so that you are up do date.  Always do this before pushing.
 - ```git add .``` Adds all changes to your queue to be committed, do this from parent directory where you cloned from.
 - ```git commit -m "message in quotes"``` Commits all added things to be pushed later, add a note to each in the quotes to denote what changes were made in this commit.
 - ```git push``` Pushes all code up to GitHub/Gogs on your branch.
 - ```git push --set-upstream origin <branch name>``` Set the branch to push to and then push.  This will likely need to be done the first time you push to the repository.


## Branch Standards
When working on a new feature in this project, it is a good idea to make a new branch.  A branch will be your own copy of the files that can be pushed and pulled from GitHub but not affect the master branch.  **Never push directly to master without permission**.  When your features are complete and tested, they will be merged with master via a pull request.  Details for how to do all this are outlined below.  For more details about git branches, use [this](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) resource.

 1. Right click in the project directory and select "git bash here".
 2. On a new line in the command window, enter the command ```git checkout -b <branch_name_here>```.  This will create a new branch and switch you over to it.  To check which branch you are on, type ```git branch```.  You should see the name of the branch you just created.
 3. After you've made changes to your code, add all of your changes to be staged by opening git bash from the project directory and typing ```git add . ```.  This will add all changes for the whole project directory.
 4. Next, commit the changes with the command ```git commit -m "message in quotes here, spaces are fine"```.  Make sure to give a descriptive name for the changes of this commit.  Example: "added CSS for help.html file" or "completed readme documentation".
 5. Push your changes to GitHub to update your branch from there using the command ```git push```.
 6. Repeat steps 3-5 until you have completed the feature you are testing.  Then it's time to make a pull request on GitHub.  Navigate to [github](https://github.com/) and find your project's repo. From there, select the "pull requests" tab at the top next to "code" and "issues".  Select the big green button "New pull request" from the righthand side.  Change the "compare" button to the branch you are working on, so that it has "base" set to "master" (or whatever you are calling your main branch) and "compare" set to the branch you have just finished.  Give your pull request a name and leave comments as needed; also, be sure to include the issue(s) that it addresses, if any, so that they can be closed when the PR is merged.  See [example](https://github.blog/2013-05-14-closing-issues-via-pull-requests/) if you don't know how to do this. Finally, select, "create pull request".
 7. Your supervisor should then be able to go to the PR and click "merge pull request", and then delete the branch afterwards.  This will push your changes into master (after resolving any conflicts that may exist), and get rid of the old branch so it was like you were never working on a different branch in the first place.