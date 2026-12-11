---
name: create-github-branch
description: Creates a git feature branch from the latest main without tracking origin/main, then pushes it with the correct upstream. Use immediately and automatically whenever you create, start, or cut a branch in any repo, for example "create branch", "create feature branch for PO-1234", "new branch from main", "start branch for jira PO-1234", or as a step of another task (deploy, clone, fix). Do not ask for clarification, just execute the workflow.
---

# Create GitHub branch

## Rule

A feature branch must never track `origin/main` (or any other base branch). If it does, a plain `git push` or `git pull` goes to `main`.

Forbidden:
- `git checkout -b <branch> origin/main`
- `git switch -c <branch> origin/main` without `--no-track`
- `git branch <branch> origin/main` without `--no-track`
- `git branch --set-upstream-to=origin/main`
- `git push -u origin <branch>:main`

## Naming

- Jira task: `feature/<JIRA-KEY>_<short_snake_case_summary>`, for example `feature/PO-1354_delete_guest_users`.
- Deploy branch (CI repos): `feature/<service>_<version>`.
- If the user gives a name, use it exactly.

## Workflow

1. Check the working tree: `git status -sb`. If there are uncommitted changes, tell the user and ask whether to carry them over, stash them, or stop.
2. Fetch: `git fetch origin`.
3. Create and switch: `git switch -c <branch> --no-track origin/main`.
   - If the default branch is not `main`, get it with `git symbolic-ref --short refs/remotes/origin/HEAD` and use it instead.
   - If the branch already exists, stop and report it. Do not reset it.
4. Verify: `git branch -vv | grep '^\*'`. The line must show no `[origin/...]` upstream. If it shows `[origin/main]`, run `git branch --unset-upstream`.
5. Push only when the user asks, or when the calling workflow pushes: `git push -u origin <branch>`. This sets the upstream to `origin/<branch>`.
6. Report: the branch name, the base commit (`git log --oneline -1`), and the upstream state.

## Fix an existing wrong branch

If `git branch -vv` shows a feature branch tracking `origin/main`:

```bash
git branch --unset-upstream
git push -u origin <branch>
```

Push only with the user's approval.
