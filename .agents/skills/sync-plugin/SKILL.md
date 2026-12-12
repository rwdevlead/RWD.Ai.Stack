---
name: sync-plugin
description: Post-merge maintainer skill for RWD.Ai.Stack. Switches to main, pulls the merged PR, cleans up the local feature branch, and updates the global rwd-ai-stack plugin from GitHub. Trigger with "/sync-plugin" or when the user says "merge complete".
---

# Sync Plugin Skill (Maintainer Only)

Use this skill after a Pull Request on `RWD.Ai.Stack` has been merged on GitHub (e.g., when the user replies `"merge complete"` or runs `/sync-plugin`).

## Instructions

1. **Identify the Merged Branch:**
   - Note the current branch name (`git branch --show-current`) before switching.
   - If there are uncommitted changes in the working tree, stop and ask the user how to handle them first.

2. **Switch to `main` & Pull Latest:**
   ```bash
   git checkout main
   git pull origin main
   ```

3. **Clean Up Merged Local Branch:**
   - If the previous branch was not `main` (and is already merged into `main`), delete it locally and prune stale remote-tracking refs:
   ```bash
   git branch -d <previous-branch>
   git fetch --prune
   ```

4. **Update Global Plugin on This Machine:**
   ```bash
   agy plugin install https://github.com/rwdevlead/RWD.Ai.Stack
   ```

5. **Verify & Remind:**
   - Run `agy plugin list` to confirm `rwd-ai-stack` is enabled at the expected version.
   - Remind the user to start a new `agy` session to load the updated plugin skills.
