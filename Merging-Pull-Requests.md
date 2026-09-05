# Merging Pull Requests

ACE Pull Requests should merge only after the work is complete and reviewed.

Before merge:

- Acceptance criteria satisfied
- CI passing
- Required review completed
- No unresolved critical review comments
- Documentation updated
- Database migrations reviewed
- Deployment impact understood

Preferred process:

```text
PR
 ↓
Review
 ↓
CI
 ↓
Approval
 ↓
Merge
 ↓
Delete branch
```

## Merge Strategy

Recommended project policy: use squash merge for small focused branches so `main` has a readable history, and use merge commits only when preserving branch history is important.

This is a recommendation, not a claim that GitHub repository settings are currently configured this way.
