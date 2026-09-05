# Git Troubleshooting

Use safe commands first. Avoid force push unless there is a specific reason and the branch owner understands the effect.

## Branch Behind Main

```bash
git checkout feature/syllabus-upload
git fetch origin
git merge origin/main
git push
```

## Merge Conflicts

Run the merge, open the conflicted files, resolve the conflict markers, then commit the resolution.

```bash
git status
git add <resolved-files>
git commit
```

## Accidentally Committing to Main

If the commit has not been pushed, create a branch at the current commit and inspect the state before doing anything else.

```bash
git branch feature/my-work
git status
```

Ask before rewriting shared history.

## Wrong Branch

If changes are uncommitted, switch carefully:

```bash
git status
git switch correct-branch
```

If Git refuses because changes would be overwritten, commit or stash intentionally before switching.

## Uncommitted Changes

```bash
git status
git diff
```

Review what changed before adding files.

## Push Rejected

Fetch and merge the latest remote changes, then push again.

```bash
git fetch origin
git merge origin/<branch-name>
git push
```

## PR Conflicts

Update your branch from `main`, resolve conflicts locally, and push.

## Detached HEAD

Create a branch before continuing work:

```bash
git switch -c feature/recover-work
```
