Branching Practice
Created branch: feature/branching-practice
Branches let you work without breaking main
main should always stay stable
Remote Sync
git fetch - check what changed on GitHub without merging
git pull origin main - download + merge main from GitHub
git push origin main - upload my commits to GitHub
git remote -v - show connected GitHub repo
Pull Request Workflow
Create branch: git checkout -b feature/branching-practice
Commit changes on that branch
Push branch: git push -u origin feature/branching-practice
On GitHub: Compare & pull request -> Create PR -> Merge
Back locally: git checkout main, git pull, git branch -d feature/branching-practice
What I Learned
Never work directly on main for new features
PRs let others review before merging
Always pull before pushing to avoid conflicts
