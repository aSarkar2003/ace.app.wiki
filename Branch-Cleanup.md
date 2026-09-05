# Branch Cleanup

After a successful merge, update local `main` and delete the local branch.

```bash
git checkout main
git pull origin main
git branch -d feature/syllabus-upload
```

Remote branch cleanup can usually be done from the GitHub Pull Request page using the delete branch button after merge.

Old branches should not accumulate unnecessarily. Keeping branches tidy makes it easier for contributors to see active work.
