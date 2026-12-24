Git Notes - Detailed Explanation
What is Git?
Git tracks every change to files. Each commit is a snapshot with an author, date, message, and unique hash. You can go back to any previous snapshot.
What is GitHub?
GitHub hosts Git repositories remotely so you can backup, share, and collaborate. Local = your laptop, Remote = GitHub.
Basic Commands Explained
git init - create a new local repo
git clone <url> - download a remote repo, creates folder + sets origin automatically. No need to mkdir before clone.
git config --global user.name / user.email - sets identity on commits
git status - shows untracked, modified, staged files. Red = unstaged, Green = staged.
git add <file> - stage changes. git add . stages everything.
git commit -m "message" - save staged snapshot. Message should be clear and in present tense.
git log --oneline - shows commit history, one line per commit.
git diff - shows unstaged changes.
Branching Explained
git branch - list branches. * means current branch.
git checkout -b feature/name - create + switch to new branch.
git checkout main - switch back to main.
Why branch? So you can experiment without breaking main. If you break the branch, main is still safe.
git merge - combine one branch into another.
Remote Sync Explained
git remote -v - shows origin URL.
git fetch - downloads remote changes but does NOT merge. Safe to check.
git pull origin main - fetch + merge. Updates local main to match GitHub.
git push origin main - uploads local commits to GitHub.
git push -u origin <branch> - pushes new branch and sets upstream so future pushes can be just git push.
If local is behind remote, you must pull first before pushing.
Pull Request Explained
A Pull Request is a request to merge a branch into main on GitHub. It is not just a merge, it is a review process.
Steps:
Push feature branch to GitHub
Click Compare & Pull Request
Write title and description of what changed and why
Create PR, review diff, then Merge
Confirm Merge creates a merge commit on GitHub
Locally sync: git checkout main, git pull origin main
Delete feature branch: git branch -d feature/name
Merge Conflict (Stretch)
A conflict happens when two branches edit the same lines differently. Git cannot decide which to keep.
To resolve:
git pull or git merge will show CONFLICT
Open the file, find <<<<<<< ======= >>>>>>> markers
Choose correct code, delete markers
git add <file>, git commit, git push
Screenshots Evidence
See screenshots/ folder for:
git log --oneline showing 3+ commits
git status showing clean tree
git push showing main -> main
GitHub PR merged page
Commands I Used In This Project
git clone, git config, git add, git commit, git push, git pull, git fetch, git branch, git checkout, git merge, git log, git status, git remote -v, git branch -d
## Evidence
This update adds detailed explanations for branching, remote sync, and PR workflow as requested in feedback.
