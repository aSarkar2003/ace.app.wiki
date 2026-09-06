# Commit Guidelines

ACE uses a lightweight conventional commit format with the below given commit types.

Commit Types and their Examples:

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
>[!NOTE]
> A commit message is as follows
> ```shell
><commit_type>(<scope>):<short_description>
>```
> An example being: 
>```powershell
>chore(stack): initialize git repo
>```

>[!TIP]
> `<scope>` is optional and can be omitted if the exact area which the commit is going to affect is not clear 

Recommended project policy: include the issue number in the Pull Request description rather than forcing every commit message to include it.
