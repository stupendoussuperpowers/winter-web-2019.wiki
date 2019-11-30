# Using Git
This task will familiarise you with the basic concepts of using git: making a repository, creating new branches, making changes in branches, and merging the branches. Go through the resources mentioned below, to get a better understanding of how git works, and what the various process imply.

- To create a new repository, use `git clone <repo-url>`, then move to the repository using `cd <repo-name>`
- A branch is basically a copy of the existing code, usually in the master branch, where you make experimental and incremental changes, such as bug fixing or adding new features. Once you are satisfied with the changes, the branch is merged with the master, and the master branch now has the updated code.
- To create a new branch, use `git checkout -b <branch-name>`. This will create a new branch, and move you to that branch. Any changes you make here will only be reflected in that particular branch, until you merge the changes.
- Now, make some changes to the file. Add the changes using `git add .`. Commit your changes, `git commit -m "<your message here>"`. Finally, try merging. Switch to the master branch, using `git checkout master`. Merge `git merge <branch-name>`. If all goes to plan, your changes will be reflected on the master branch.
- Try this using multiple branches.
- Before making changes to a branch, make sure you have the most recent version of the master. To do this, use `git pull origin master`

## Resources
- https://dev.to/neshaz/how-to-use-git-merge-the-correctway-25pd
- https://medium.com/@ashk3l/a-visual-introduction-to-git-9fdca5d3b43a