# Git & GitHub Labs

Put proof for each task in `solutions/`. Every task is independent and uses its own practice repo.

## Basic Tasks
**Deadline: Sun 3 Jan**

### Task 1: Setup & First Repository
1. **Configure Git:** Set your user.name, user.email and set the default branch name to main (git config --global init.defaultBranch main).
2. **Create a Repo:** Create a folder named git-lab-1, run git init, and add a README.md file.
3. **Ignore Files:** Create a .gitignore that ignores *.log files and a secrets/ folder. Create app.log and secrets/key.txt and confirm git status does not show them.
4. **Commit History:** Make at least 3 commits with clear messages and show the history with git log --oneline.

### Task 2: Staging & Comparing Changes
1. **Working vs Staged:** Edit two files. Show the difference between git diff and git diff --staged after staging only one of them.
2. **Partial Staging:** Make two unrelated changes in the same file and use git add -p to commit only one of them.
3. **Compare Commits:** Use git diff to compare the last commit with the one before it (HEAD~1 HEAD).
4. **Inspect a Commit:** Use git show to display the changes of a specific commit.

### Task 3: Undoing Changes
1. **Discard & Unstage:** Discard a change in the working directory with git restore, then unstage a staged file with git restore --staged.
2. **Fix the Last Commit:** Make a commit with a typo in the message, then fix the message (and add a forgotten file) using git commit --amend.
3. **Revert:** Make a bad commit and undo it with git revert. Show that history now has both commits.
4. **Reset:** In a copy of the repo, try git reset --soft HEAD~1 and git reset --hard HEAD~1. Show git status after each and explain the difference.

> *Note: Never use reset --hard on work you haven't committed or pushed somewhere.*

### Task 4: Stashing
1. **Work in Progress:** Start editing a file on main without committing.
2. **Stash:** Save the work with git stash push -m "wip: description" and confirm the working directory is clean.
3. **Switch Context:** Create and switch to a branch called hotfix, commit a small fix there, then return to main.
4. **Restore:** Bring your work back with git stash pop and show git stash list before and after.

## Intermediate Tasks
**Deadline: Mon 4 Jan**

### Task 5: Branching & Merging
1. **Feature Branch:** Create a branch called feature/login from main and make 2 commits on it.
2. **Fast-Forward Merge:** Merge feature/login into main while main has no new commits. Show that it was a fast-forward.
3. **Three-Way Merge:** Create feature/signup, commit on it, also commit on main, then merge feature/signup into main to get a merge commit.
4. **Clean Up:** Delete the merged branches and show the result with git log --oneline --graph --all.

### Task 6: Merge Conflicts
1. **Create a Conflict:** On two different branches, change the same line of the same file differently.
2. **Resolve:** Merge the branches, open the file, resolve the conflict markers manually, then complete the merge.
3. **Abort:** Create a second conflict and cancel it with git merge --abort.
4. **Verify:** Show the final file content and the history graph.

### Task 7: Remote Repositories with GitHub
1. **SSH Key:** Generate an SSH key (ssh-keygen -t ed25519), add the public key to GitHub and test with ssh -T git@github.com.
2. **Push:** Create a new empty GitHub repo named git-lab-remote, add it as origin and push your local main branch using the SSH URL.
3. **Clone:** Clone the repo into a second folder (simulating a teammate), make and push a commit from there.
4. **Fetch vs Pull:** Back in the first folder, run git fetch and show git log --oneline --all (main vs origin/main) before running git pull.

> *Note: Never paste or screenshot your private key (id_ed25519). Only the .pub file goes to GitHub.*

## Advanced Tasks (Real Scenarios)
**Deadline: Tue 5 Jan**

### Task A: Team Workflow with Pull Requests
1. **Protect Main:** In git-lab-remote, add a branch protection rule (or ruleset) on main that requires a pull request before merging.
2. **Feature Work:** Create feature/readme-update, commit, push it and open a pull request on GitHub.
3. **Review & Merge:** Leave a review comment on the PR, address it with a new commit, then merge using Squash and merge and delete the branch.
4. **Release Tag:** Pull the updated main, create an annotated tag v1.0.0 and push it with git push origin v1.0.0. Show it under Releases/Tags on GitHub.

### Task B: Clean History with Rebase
1. **Messy Branch:** Create feature/cleanup and make 4 small commits with messages like "wip", "fix", "fix again".
2. **Interactive Rebase:** Use git rebase -i to squash them into one commit with a clear message.
3. **Rebase onto Main:** Add a new commit on main, then rebase feature/cleanup onto main so the history is a straight line.
4. **Push Safely:** Push the rewritten branch with git push --force-with-lease and explain why you must never rebase a shared branch like main.

### Task C: Disaster Recovery
1. **Lose Work:** Make 2 commits, then run git reset --hard HEAD~2 so they disappear from git log.
2. **Recover:** Find the lost commits with git reflog and restore them (git reset --hard <hash> or a new branch).
3. **Leaked Secret:** Commit a file named .env with a fake password, then remove it from tracking with git rm --cached, add it to .gitignore and commit.
4. **Explain:** Write 3–4 lines on why the secret is still in history, why the real fix is to rotate the secret, and which tool rewrites history (git filter-repo).

> *Note: Use a fake value only. This is the same lesson as the AWS access key.*

### Task D: Portfolio Repository
1. **Create Repo:** Create a public GitHub repo named devops-labs with folders docker/, ansible/ and kubernetes/ and a README.md describing each lab.
2. **One Branch per Lab:** Add each set of past lab files on its own branch (labs/docker, labs/ansible, labs/kubernetes) and merge each through a pull request.
3. **Fix via PR:** Pick one item from the past-labs fix list (e.g. the production Dockerfile) and fix it in a new branch + pull request with a clear description.
4. **Release:** Tag the final state as v1.0.0 and link the repo in your GitHub profile.

> *Note: Check every file for passwords and keys before pushing — this repo is public.*
