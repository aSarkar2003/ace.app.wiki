# Creating a Branch

Contributors should not normally develop directly on `main`. Create a branch **ON YOUR FORK** for each issue.

Before creating a branch:

```bash
git checkout main
git pull origin main
```

Create feature branches using:

```bash
git checkout -b feature/<short-name>
```

Examples:

```bash
git checkout -b feature/syllabus-upload
git checkout -b feature/timetable-generator
git checkout -b feature/student-dashboard
```

Bug fixes:

```bash
git checkout -b fix/pdf-parser-error
git checkout -b fix/timetable-overlap
```

Documentation:

```bash
git checkout -b docs/architecture
```

Refactoring:

```bash
git checkout -b refactor/agent-service
```

Chores:

```bash
git checkout -b chore/docker-setup
```

## Branch Naming Rules

- Use lowercase words separated by hyphens.
- Start with the contirbutor's first name in smallcaps followed by a / followed by a category:  `feature/`, `fix/`, `docs/`, `refactor/`, or `chore/`.
- For example: `atanu/feature/pdf-summary` or `atanu/create-repo`
- Keep names short but specific.
- Match the issue scope.
- Avoid names like `changes`, `work`, `stuff`, or `update`.
