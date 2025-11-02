# Pull Request Workflow for GeekyGhost/ComfyUI-SongBloom-42

## Creating PRs Within This Fork

This fork (`GeekyGhost/ComfyUI-SongBloom-42`) is maintained as a standalone project. PRs should be created **within this repository**, not to the upstream `fredconex/ComfyUI-SongBloom`.

### Using GitHub Web UI

1. Go to https://github.com/GeekyGhost/ComfyUI-SongBloom-42/pulls
2. Click "New pull request"
3. **IMPORTANT**: Click "compare across forks" to reveal repository selectors
4. Configure as follows:
   - **base repository**: `GeekyGhost/ComfyUI-SongBloom-42`
   - **base branch**: `main` (or your preferred default branch)
   - **head repository**: `GeekyGhost/ComfyUI-SongBloom-42`
   - **compare branch**: Your feature branch
5. Create the pull request

### Using GitHub CLI

```bash
# Template for creating PR within this fork
gh pr create \
  --repo GeekyGhost/ComfyUI-SongBloom-42 \
  --base main \
  --head <your-feature-branch> \
  --title "Your PR Title" \
  --body "Your PR description"
```

### For Claude Code Sessions

When instructing Claude to create PRs, explicitly specify:
- Base repository: `GeekyGhost/ComfyUI-SongBloom-42`
- Base branch: `main`
- PRs should target this fork, not upstream

## Contributing to Upstream

If you want to contribute changes back to `fredconex/ComfyUI-SongBloom`:

```bash
gh pr create \
  --repo fredconex/ComfyUI-SongBloom \
  --base main \
  --head GeekyGhost:your-feature-branch
```

Or use the GitHub web UI and ensure base repository is set to `fredconex/ComfyUI-SongBloom`.
