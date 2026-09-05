# Commit Guidelines

ACE uses a lightweight conventional commit format.

Examples:

```text
feat: add syllabus PDF upload
fix: prevent timetable overlap
docs: add local setup guide
refactor: isolate AI provider
test: add timetable validation tests
chore: update Docker configuration
```

## Guidelines

- Keep commits focused.
- Do not commit unrelated changes.
- Do not use meaningless messages such as `update`, `changes`, or `stuff`.
- Commit working logical units where possible.
- Make sure local verification still passes before pushing.

Recommended project policy: include the issue number in the Pull Request description rather than forcing every commit message to include it.
