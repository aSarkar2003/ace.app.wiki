# Bug Fix Workflow

```text
Bug discovered
 ↓
Create / select Issue
 ↓
Document reproduction
 ↓
Create fix branch
 ↓
Implement fix
 ↓
Add regression test
 ↓
Create PR
 ↓
Link Issue
 ↓
Review
 ↓
Merge
```

Example:

```text
Issue:
PDF parser fails on scanned syllabus

Branch:
fix/pdf-parser-ocr
```

When practical, bug fixes should include regression tests. A regression test proves that the bug is fixed and helps keep it from returning.
