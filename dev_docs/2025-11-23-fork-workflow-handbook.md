# Fork Workflow Handbook

## Branch Strategy

- `main` → Mirror of upstream (original author). Never commit directly here.
- `dev` → Your development branch. All work happens here.

## Remotes

```
origin    → https://github.com/hw92/PyPortfolioOpt.git (your fork)
upstream  → https://github.com/robertmartin8/PyPortfolioOpt.git (original)
```

## Sync Workflow

### Option A: Using GitHub UI (Recommended)

1. **On GitHub**: Click "Sync fork" button on your fork's main page
2. **On Mac**:
   ```bash
   git checkout main
   git pull origin main
   git checkout dev
   git merge main
   git push origin dev
   ```

### Option B: Using Command Line

```bash
# Fetch upstream changes
git fetch upstream

# Update local main
git checkout main
git merge upstream/main
git push origin main

# Merge into dev
git checkout dev
git merge main
git push origin dev
```

## When to Sync

- Before starting new work
- Periodically (weekly/monthly)
- When upstream has updates you need

## Quick Reference

| Task | Command |
|------|---------|
| Check current branch | `git branch` |
| Switch to dev | `git checkout dev` |
| Switch to main | `git checkout main` |
| View remotes | `git remote -v` |
| Fetch all updates | `git fetch --all` |

## Golden Rules

1. Never commit directly to `main`
2. Always work on `dev` (or feature branches off `dev`)
3. Keep `main` as a clean mirror of upstream
4. Sync regularly to avoid large merge conflicts
