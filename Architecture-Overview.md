# Architecture Overview

Current state: ACE is in **Planning / Foundation**. The following architecture is planned and should not be treated as already implemented.

Planned architecture:

```text
Student Browser
      ↓
Frontend
      ↓
Backend API
      ↓
Agent Orchestrator
      ↓
AI Provider
      ↓
PostgreSQL
```

## Planned Responsibilities

Frontend: student dashboard, authentication screens, timetable UI, syllabus upload, task review, and progress views.

Backend API: authentication, student data, task management, timetable operations, syllabus processing, AI orchestration, validation, and persistence.

Document processing: upload syllabus PDFs, extract text, handle OCR fallback when needed, and convert content into structured academic data.

Agent tools: controlled operations for reading academic state, creating tasks, updating study sessions, reading syllabi, and validating proposed changes.

Academic state: student profile, subjects, tasks, timetables, syllabi, study plans, and progress.

Task generation: transform syllabus and deadlines into reviewable study tasks.

Timetable: schedule study sessions around availability, classes, tasks, deadlines, and conflicts.

Adaptive planning: update future study work based on progress while preserving completed work.
