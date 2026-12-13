# Advanced Git Commands

| Command | Purpose |
|---|---|
| git status | Check repository status |
| git log --oneline | View compact commit history |
| git diff | View uncommitted changes |
| git diff --staged | View staged changes |
| git branch | List branches |
| git switch -c branch-name | Create and switch to a branch |
| git stash | Temporarily save uncommitted changes |
| git stash pop | Restore stashed changes |
| git merge branch-name | Merge another branch |
| git cherry-pick commit-id | Apply a specific commit |
| git rebase main | Reapply commits on top of main |
| git restore filename | Discard unstaged file changes |
| git remote -v | View remote repositories |
| git fetch origin | Download remote updates |
| git pull origin main | Fetch and integrate remote changes |
| git push origin branch-name | Push a branch to GitHub |

## Important Notes

- Branching allows multiple developers to work independently.
- Merging combines changes from different branches.
- Rebasing moves commits onto a new base.
- Cherry-picking applies a selected commit.
- Stashing temporarily saves unfinished changes.

Always check the repository status before performing operations that may overwrite or discard work.
