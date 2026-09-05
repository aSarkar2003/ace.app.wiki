# Working on Issues

ACE work starts from GitHub Issues.

1. Find an existing issue.
2. Read the complete description.
3. Check the acceptance criteria.
4. Check dependencies.
5. Check priority.
6. Assign the issue if appropriate.
7. Create a branch.
8. Keep implementation restricted to the issue.
9. Update the issue if requirements change.

Unrelated work should receive a separate issue and branch. This keeps reviews smaller and makes the project history easier to follow.

Example:

```text
Issue #21
Implement syllabus PDF upload

Branch:
feature/syllabus-upload
```

Example:

```text
Issue #34
Implement workload calculation

Branch:
feature/workload-calculation
```

Issue numbers should always be checked against GitHub before use. The examples above refer to the existing ACE backlog as created in `rbijo/ace.app`.
