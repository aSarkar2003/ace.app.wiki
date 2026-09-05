# ACE Wiki

ACE = AI Companion for Education.

ACE is a planned education companion application for students. The project is intended to help students manage academic tasks, process syllabus documents, generate study plans, build timetables, and adapt planning based on progress.

Current development state: **Planning / Foundation**.

Repository: [https://github.com/rbijo/ace.app](https://github.com/rbijo/ace.app)

## How Development Works

ACE development is organized around GitHub Issues. A contributor selects an issue, creates a focused branch, implements only the scoped work, tests it, opens a Pull Request into `main`, links the issue, responds to review, and merges only after the definition of done is met.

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

## Important Pages

- [Getting Started](Getting-Started)
- [Development Environment](Development-Environment)
- [Git Workflow](Git-Workflow)
- [Working on Issues](Working-on-Issues)
- [Pull Requests](Pull-Requests)
- [Code Review](Code-Review)
- [Architecture Overview](Architecture-Overview)
- [Issue Backlog](Issue-Backlog)
- [Definition of Done](Definition-of-Done)
- [Wiki Navigation](Wiki-Navigation)

## Quick Start

1. Open the [ACE issues page](https://github.com/rbijo/ace.app/issues).
2. Pick an issue that matches your area and priority.
3. Read the full issue body and acceptance criteria.
4. Create a branch from the latest `main`.
5. Keep the change focused on that issue.
6. Open a Pull Request and link the issue with `Closes #<number>`.
7. Address review comments and keep CI passing.
