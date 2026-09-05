# Feature Development

```text
Requirement
 ↓
Issue
 ↓
Design
 ↓
Branch
 ↓
Implementation
 ↓
Tests
 ↓
PR
 ↓
Review
 ↓
Merge
```

Major ACE features should be broken into smaller issues that can be reviewed independently.

Instead of:

```text
Build entire AI system
```

Split into:

```text
AI service abstraction
Syllabus analysis agent
Task generation agent
Agent tool registry
Adaptive planning
AI evaluation
```

Keep each Pull Request tied to a specific issue and acceptance criteria.
