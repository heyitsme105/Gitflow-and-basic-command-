Git Workflow and Basic Commands
This project practices the fundamental version control workflow used by DevOps and software engineering teams.
Overview
Git is a distributed version control system. GitHub is a remote hosting platform for Git repositories. Together they allow teams to track changes, collaborate without overwriting each other, and review code before merging.
1. Repository Setup
Initialized a local Git repository and cloned a GitHub repository.
Configured global identity:
git config --global user.name "smith"
git config --global user.email "smitholajuwonlo7@gmail.com"
Created README.md as the first file, staged it with git add, saved it with git commit, and pushed it with git push.
A commit is a snapshot of the project at a point in time with a clear message.
2. Branching and Merging
A branch is an independent line of development. main should always stay stable.
Created feature branch: git checkout -b feature/branching-practice
Made changes only on the feature branch, so main was not broken.
After review, merged the branch back into main via Pull Request.
Deleted the feature branch after merging to keep the repo clean.
3. Remote Sync
Remote = the GitHub copy of the repo. Local = the copy on my laptop.
git remote -v shows the connected GitHub URL.
git fetch checks for changes on GitHub without merging.
git pull origin main downloads + merges changes from GitHub into local main.
git push origin main uploads local commits to GitHub.
git push -u origin feature/branching-practice pushes a new branch and sets upstream tracking.
4. Pull Request Workflow
Create feature branch
Edit docs/notes.md on that branch
Commit with clear message
Push branch to GitHub
On GitHub: Compare & Pull Request -> Create Pull Request
Describe changes, request review
Merge Pull Request -> Confirm Merge
Locally: git checkout main, git pull origin main, git branch -d feature/branching-practice
5. What I Learned
Never work directly on main for new features.
PRs allow review and discussion before code enters main.
Always pull before pushing to avoid conflicts.
Clear commit messages make history readable.
Screenshots in screenshots/ provide evidence of commands used.
Repository Structure
README.md - project overview and workflow explanation
docs/notes.md - detailed Git commands and concepts
screenshots/ - terminal screenshots of git log, git status, git push, PR merge
How to Verify
git log --oneline - see commit history
git branch - see branches
git remote -v - see remote
git status - see working tree state
