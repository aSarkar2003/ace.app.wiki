# Getting Started

ACE = AI Companion for Education. The repository is [rbijo/ace.app](https://github.com/rbijo/ace.app), and the current development state is **Planning / Foundation**.

This page helps a new collaborator prepare their machine and understand the project before picking up an issue.

## Repository Structure

Current: the repository is in planning and foundation work. Do not assume final frontend, backend, database, CI, or Docker files already exist until you can see them in the repository.

Planned repository areas include frontend, backend, shared configuration, tests, documentation, and infrastructure.

## Required Software

- Git
- A GitHub account with access to `rbijo/ace.app`
- A code editor
- A terminal

Planned or likely requirements as implementation issues are completed:

- Node.js for frontend or JavaScript tooling, if selected by the technology stack issue
- Docker for local services and reproducible development
- Database client tooling when the database layer exists
- Python tooling if documentation or processing tasks require it

## Clone the Repository

```bash
git clone https://github.com/rbijo/ace.app.git
cd ace.app
```

## Verify the Environment

These commands are safe general checks:

```bash
git --version
git status
```

Planned commands, to use only after the relevant files exist:

```bash
# Planned: install project dependencies when package files exist
# npm install

# Planned: start the application when development scripts exist
# npm run dev

# Planned: run tests when test scripts exist
# npm test
```
