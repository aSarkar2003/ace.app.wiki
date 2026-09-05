# Git Workflow

ACE development follows this lifecycle:

```text
Issue
  ↓
Branch
  ↓
Development
  ↓
Commit
  ↓
Push
  ↓
Pull Request
  ↓
Review
  ↓
CI
  ↓
Merge
  ↓
Delete Branch
```

## Stages

Issue: start from an existing GitHub Issue in [rbijo/ace.app](https://github.com/rbijo/ace.app/issues). The issue defines the problem, scope, labels, priority, and acceptance criteria.

Branch: create a focused branch from the latest `main`. Do not normally develop directly on `main`.

Development: implement only the work required for the selected issue. Create a separate issue and branch for unrelated work.

Commit: commit logical units with clear messages, using the lightweight conventional format documented in [Commit Guidelines](Commit-Guidelines).

Push: push the branch to GitHub so a Pull Request can be opened.

Pull Request: open a Pull Request into `main`, describe the change, link the issue, and include testing notes.

Review: respond to review comments through code changes or explicit discussion.

CI: recommended project policy is that CI should pass before merge. If CI is not yet configured, reviewers should rely on documented local verification.

Merge: merge only when the [Definition of Done](Definition-of-Done) is satisfied.

Delete Branch: delete merged branches so the repository stays easy to navigate.
