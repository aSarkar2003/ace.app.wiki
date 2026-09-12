# Branch Cleanup

After a successful merge, update local `main` and _delete the local branch_ or if you wish to work on it later refer to **Reusing Old Branches** below.

```bash
git checkout main
git pull origin main
git branch -d feature/syllabus-upload
```

Remote branch cleanup can usually be done from the GitHub Pull Request page using the delete branch button after merge.

Old branches should not accumulate unnecessarily. Keeping branches tidy makes it easier for contributors to see active work.
# Reusing Old Branches
If for some reason the branch created serves a good purpose to further work on without creating a new one follow the commands below to update the branch with the latest code to continue working
```shell
git checkout user/backend-development
git fetch origin
git merge origin/main
git push origin user/backend-development
```