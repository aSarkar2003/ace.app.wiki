# Linking Issues and Pull Requests

GitHub recognizes keywords that connect Pull Requests to Issues.

```text
Closes #21
Fixes #34
Resolves #42
```

These create an explicit relationship between the PR and issue. When the PR is merged, GitHub can close the linked issue automatically.

Example:

```markdown
Closes #21
```

Replace `#21` with the actual issue number.

The PR title should describe the implementation. The issue title describes the requirement, problem, or planned work. For example, the issue might be `Implement syllabus PDF upload`, while the PR title might be `feat: add validated syllabus upload form`.
