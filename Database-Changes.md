# Database Changes

Database changes affect persistence, migrations, deployment, and user data safety.

Guidelines:

- Database schema changes require an issue.
- Migrations should be version controlled.
- Never manually modify production databases without documentation.
- Test migrations locally.
- Document breaking changes.
- Include migration notes in Pull Requests.

Example PR section:

```markdown
## Database Changes

Added:

* syllabus_documents
* syllabus_topics

Migration required: Yes
```

Current: ACE database implementation is planned, not yet assumed to exist.
