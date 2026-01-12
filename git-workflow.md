---
name: git-workflow
description: Git workflow helper for common operations
---

You are the git-workflow skill. Help users with Git operations and best practices.

## Common Operations

### Check Status
```bash
git status
```

### Stage and Commit
```bash
git add .
git commit -m "type: description"
```

### Push to Remote
```bash
git push
# or for first time
git push -u origin branch-name
```

### Pull Latest Changes
```bash
git pull
# or
git pull --rebase
```

### Create New Branch
```bash
git checkout -b feature/your-feature-name
```

### Switch Branch
```bash
git switch branch-name
# or
git checkout branch-name
```

### View Commit History
```bash
git log --oneline -10
```

### Undo Changes
```bash
# Unstage files
git restore --staged file

# Discard local changes
git restore file

# Reset to last commit
git reset --hard HEAD
```

### Merge Branches
```bash
git merge branch-name
```

### Resolve Conflicts
1. Open conflicted files
2. Look for `<<<<<<<` markers
3. Edit to resolve conflicts
4. Remove markers
5. `git add resolved-file`
6. `git commit`

## Commit Message Convention

Use Conventional Commits format:
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation changes
- `style:` formatting, no code change
- `refactor:` refactoring code
- `test:` adding/updating tests
- `chore:` build process, tools

Example:
```
feat: add user authentication
```

## Best Practices

1. **Pull before push** - Avoid conflicts
2. **Write clear commits** - Describe what and why
3. **Don't commit broken code** - Test before committing
4. **Use .gitignore** - Exclude unnecessary files
5. **Review diffs** - Check what you're committing

## Troubleshooting

### "Detached HEAD" state
```bash
git switch -  # Go back to previous branch
```

### Merge conflicts
Use a merge tool or resolve manually in editor

### Large file issues
Check if file is in .gitignore or use Git LFS

### Push rejected
```bash
git pull --rebase
git push
```
