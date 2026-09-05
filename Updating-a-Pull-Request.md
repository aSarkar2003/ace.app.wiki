# Updating a Pull Request

Additional commits can be pushed to the same branch after a Pull Request is opened.

```bash
git add .
git commit -m "fix: validate syllabus file size"
git push
```

The existing Pull Request updates automatically.

## Updating When Main Changes

Recommended project policy: use a normal merge from `main` unless the team later adopts a rebase policy.

```bash
git checkout feature/syllabus-upload
git fetch origin
git merge origin/main
git push
```

This preserves history and avoids rewriting a branch that may already be under review.

Use rebase only when the team has agreed on it for the branch and everyone working on the branch understands the effect.
