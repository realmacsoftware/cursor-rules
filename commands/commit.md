---
description: /commit - Stage, commit, and push changes to remote
globs: 
alwaysApply: false
---

# /commit Command

When the user invokes `/commit` or `/commit <message>`, stage all changes, create a commit, and push to the remote repository without creating a pull request. This is useful for saving work in progress or making incremental commits during development.

## Prerequisites

- User should be on a feature or fix branch (not `main` or `master`)

## Steps

1. **Check current state** (run in parallel):
   - `git status` to see all changes
   - `git diff --staged` and `git diff` to review changes
   - `git branch --show-current` to confirm the current branch
   - `git log --oneline -5` to see recent commit style

2. **Validate branch**:
   - If on `main` or `master`, warn the user and ask if they want to create a new branch first or proceed anyway
   - If there are no changes to commit, inform the user and stop

3. **Stage and commit**:
   - Stage all relevant changes with `git add`
   - If the user provided a message (e.g., `/commit fix typo`), use it as the commit message
   - Otherwise, analyze the changes and write a clear, concise commit message following the repository's commit style
   - Commit using a HEREDOC format:
     ```bash
     git commit -m "$(cat <<'EOF'
     Your commit message here
     EOF
     )"
     ```

4. **Push to remote**:
   - Push the branch with `git push -u origin HEAD`
   - If the push fails due to upstream changes, inform the user and suggest `git pull --rebase`

5. **Confirm success**:
   - Report the branch name and commit SHA
   - Let the user know they can run `/PR` when ready to open a pull request

## Important Notes

- Never force push or use `--no-verify`
- If there are no changes to commit, inform the user
- If already on `main`/`master`, warn the user and ask how to proceed
- Always request `git_write` and `network` permissions for these operations
- This command does NOT create a pull request—use `/PR` when ready for review
