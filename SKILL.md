---
name: git-merge-to-dev
description: Automatically merge the current branch into the dev branch with strict checks, local and remote sync, type checking (tc), and safe conflict resolution. Use this skill when the user requests to merge their current branch into the 'dev' branch, or when executing a structured git merge workflow to 'dev'.
---

# Git Merge to Dev Workflow

This skill guides you through a robust, step-by-step workflow to safely merge your current feature branch into the `dev` branch. It ensures branch synchronization, performs static type checks (`tc`), and implements a safe conflict resolution strategy that delegates complex conflicts to the user.

## Workflow State Persistence

Because git merge conflicts can interrupt execution and require user intervention, this workflow uses a state file `/home/ubuntu/.git_merge_to_dev_state.json` to track progress. 

**CRITICAL:** At the start of every execution of this skill, you **MUST** check if this state file exists:
1. **If the state file exists:** Read the state file to resume from the last recorded step (specifically Step 4 or Step 5).
2. **If the state file does NOT exist:** Initialize a new merge process from Step 1.

---

## Step-by-Step Workflow

### Step 1: Sync Current Branch with Remote
Ensure the current local branch is perfectly aligned with its remote counterpart.
1. Save the name of the current branch (e.g., `feature-branch`) to the state file.
2. Run `git status` to check for uncommitted changes. If there are uncommitted changes, ask the user to commit or stash them before proceeding.
3. Push any local commits that have not yet been pushed to the remote repository:
   ```bash
   git push origin <current-branch>
   ```
4. Update the state file with the current branch name and set `step` to `2`.

### Step 2: Run Type Checking (`tc`)
Run the project's type checking script/command to verify there are no TypeScript or compile-time type errors before attempting a merge.
1. Search the project (e.g., `package.json` scripts) for type-checking commands (commonly `npm run tc`, `pnpm tc`, `yarn tc`, or `tsc --noEmit`).
2. Execute the type check command.
3. **If type checking fails:** Stop immediately, report the type errors to the user, and ask them to fix the errors before resuming.
4. **If type checking succeeds:** Update the state file and set `step` to `3`.

### Step 3: Sync Dev Branch
Switch to the local `dev` branch and ensure it is fully synchronized with the remote `dev` branch.
1. Fetch all remote updates:
   ```bash
   git fetch origin
   ```
2. Switch to the `dev` branch:
   ```bash
   git checkout dev
   ```
3. Pull the latest changes from the remote `dev` branch to ensure local and remote are identical:
   ```bash
   git pull origin dev
   ```
4. Update the state file and set `step` to `4`.

### Step 4: Merge Current Branch into Dev
Attempt to merge the feature branch into the `dev` branch with automated and safe manual conflict handling.
1. Run the merge command:
   ```bash
   git merge <current-branch>
   ```
2. **Scenario A: No Conflicts (Fast-Forward or Clean Merge)**
   - Proceed immediately to **Step 5**.
3. **Scenario B: Merge Conflicts Occurred**
   - Identify which files have conflicts using `git status`.
   - **Determine Conflict Complexity:**
     - **Non-business conflicts** (e.g., simple configuration files, lockfiles like `package-lock.json` or `pnpm-lock.yaml`, import order, formatting, or trivial additions) can be resolved automatically or programmatically.
     - **Complex/Business conflicts** (e.g., modifications to the same logical blocks of code, business logic changes, complex UI changes) **MUST NOT** be resolved by you.
   - **Action for Complex Conflicts:**
     - Save the state to `/home/ubuntu/.git_merge_to_dev_state.json` with `step: 4` and `status: "waiting_user_conflict_resolution"`.
     - Inform the user about the specific conflicting files and ask them to manually resolve the conflicts.
     - **Stop execution and wait for user response.** Once the user resolves conflicts and replies, resume from this step, verify that conflicts are resolved (`git diff --name-only --diff-filter=U` is empty), and proceed.

### Step 5: Post-Merge Verification & Push
Verify the merged codebase and push the finalized `dev` branch to remote.
1. Run the type checking command (`tc`) again on the merged `dev` branch to ensure the merge did not introduce new type errors.
2. **If type checking fails after merge:**
   - Save state as `step: 5` and `status: "type_check_failed"`.
   - Report the errors to the user. Do not push.
3. **If type checking succeeds:**
   - Push the merged `dev` branch to the remote repository:
     ```bash
     git push origin dev
     ```
   - Switch back to the original feature branch:
     ```bash
     git checkout <current-branch>
     ```
   - Delete the state file `/home/ubuntu/.git_merge_to_dev_state.json`.
   - Report successful completion to the user.

---

## State File Schema
The state file `/home/ubuntu/.git_merge_to_dev_state.json` must follow this JSON structure:
```json
{
  "current_branch": "feature-branch",
  "target_branch": "dev",
  "step": 4,
  "status": "waiting_user_conflict_resolution",
  "updated_at": "2026-05-25T08:00:00Z"
}
```
