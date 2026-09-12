# Getting Started

ACE stands for **AI Companion for Education**.

Repository: https://github.com/rbijo/ace.app

Current development state: **Planning / Foundation**

This page helps new collaborators prepare their development environment, obtain their own copy of the repository, create a working branch, and contribute changes through the ACE GitHub workflow.

## Before You Start

You should have:

* A GitHub account
* Access to the ACE repository
* Git
* A code editor
* A terminal
* Node.js 18+
* Python 3.11+
* Docker

Depending on the issue you are working on, additional tools or dependencies may be required.

## Repository Structure

The repository is organized into logical areas:

```text
ace.app/

├── frontend/        # Next.js frontend
├── backend/         # FastAPI backend
├── shared/          # Shared types, schemas, constants, and data models
├── tests/           # Integration, E2E tests, and shared fixtures
├── docs/            # Architecture and developer documentation
└── infrastructure/  # Docker, deployment, and CI/CD configuration
```

Some directories and services may still be under development because ACE is currently in the Planning / Foundation stage.

## 1. Fork the Repository

Contributors should normally work from their own fork.

Open:

https://github.com/rbijo/ace.app

Select **Fork** and create a fork under your GitHub account.

Your fork will become your personal copy of the repository where you can safely create branches and push changes.

## 2. Clone Your Fork

Clone **your fork**, not the upstream repository:

```bash
git clone https://github.com/YOUR-USERNAME/ace.app.git
cd ace.app
```

Replace `YOUR-USERNAME` with your GitHub username.

## 3. Configure the Upstream Repository

Add the main ACE repository as `upstream`:

```bash
git remote add upstream https://github.com/rbijo/ace.app.git
```

Verify the remotes:

```bash
git remote -v
```

You should have:

```text
origin    https://github.com/YOUR-USERNAME/ace.app.git
upstream  https://github.com/rbijo/ace.app.git
```

`origin` is your fork.

`upstream` is the main ACE repository.

## 4. Keep Your Fork Updated

Before starting new work, synchronize your local repository with `main`:

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

This helps ensure that your new work starts from the latest ACE code.

## 5. Choose an Issue

Work should normally be associated with an existing GitHub Issue.

Review the available issues:

https://github.com/rbijo/ace.app/issues

Before starting development:

* Read the issue carefully.
* Check whether someone is already working on it.
* Review the relevant labels.
* Understand the expected result.
* Check the Definition of Done.

For label meanings, see:

https://github.com/rbijo/ace.app/wiki/GitHub-Labels

For completion requirements, see:

https://github.com/rbijo/ace.app/wiki/Definition-of-Done

## 6. Create a Branch

Do not develop directly on `main`.

Create a dedicated branch for your issue.

Branch naming conventions:

```text
feature/
fix/
chore/
docs/
refactor/
test/
```

Examples:

```text
feature/syllabus-upload
fix/authentication-error
docs/backend-setup
test/pdf-processing
```

Detailed branch instructions:

https://github.com/rbijo/ace.app/wiki/Creating-a-Branch

## 7. Install Dependencies

Install only the dependencies required by the part of ACE you are working on.

### Frontend

When the frontend package files are available:

```bash
cd frontend
npm install
```

### Backend

Create and activate a Python virtual environment:

```bash
cd backend
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install backend dependencies when the project requirements are available:

```bash
pip install -r requirements.txt
```

## 8. Configure Environment Variables

Do not commit secrets to Git.

When the environment template is available:

```bash
cp .env.example .env
```

Add the required local configuration to `.env`.

Typical configuration may include database, Supabase, authentication, and AI service settings.

Never commit:

```text
.env
```

or any file containing credentials or private keys.

## 9. Start Local Services

Docker is used to provide reproducible development environments.

When the project's Docker configuration is available:

```bash
docker compose up
```

Use the service instructions associated with the issue you are working on.

Do not assume every ACE service is already implemented while the project remains in the foundation stage.

## 10. Develop and Test

Make your changes only within your assigned branch.

Run the appropriate checks before committing.

### Frontend

Expected tooling includes:

```text
Next.js
React
TypeScript
Vitest
```

### Backend

Expected tooling includes:

```text
FastAPI
Python
pytest
SQLAlchemy
Alembic
```

### End to End

Critical user journeys will use:

```text
Playwright
```

Testing requirements will expand as the implementation progresses.

## 11. Commit Your Changes

Use lightweight Conventional Commit style messages.

Examples:

```text
feat: add syllabus upload
fix: resolve timetable conflict
docs: update backend setup
test: add PDF processing tests
refactor: simplify authentication service
chore: update dependencies
```

Keep commits focused and avoid unrelated changes.

## 12. Push Your Branch

Push your branch to your fork:

```bash
git push -u origin YOUR-BRANCH-NAME
```

Example:

```bash
git push -u origin feature/syllabus-upload
```

## 13. Create a Pull Request

Open your fork on GitHub.

GitHub should offer the option to create a Pull Request from your branch.

The Pull Request should target:

```text
rbijo/ace.app → main
```

Link the Pull Request to the relevant Issue so the relationship between the work and the project backlog is clear.

Detailed Pull Request guidance:

https://github.com/rbijo/ace.app/wiki/Pull-Requests

ACE does **not** use a Pull Request template. Contributors are free to explain their implementation, decisions, testing, screenshots, and other relevant information in their own way.

## 14. Review and Changes

The Pull Request may receive review comments or requested changes.

Make any required changes on the **same branch**.

Then push the new commits:

```bash
git push
```

The Pull Request will update automatically.

## 15. Merge

Once the Pull Request has been reviewed and approved, it can be merged into:

```text
main
```

After the merge, the feature or fix becomes part of the main ACE codebase.

## 16. Clean Up

After your Pull Request has been merged, remove the local branch if it is no longer needed:

```bash
git checkout main
git branch -d YOUR-BRANCH-NAME
```

Update your local `main`:

```bash
git fetch upstream
git merge upstream/main
```

Optionally remove the branch from your fork:

```bash
git push origin --delete YOUR-BRANCH-NAME
```

## Recommended Contribution Flow

```text
Fork
  ↓
Clone
  ↓
Configure Upstream
  ↓
Update main
  ↓
Choose Issue
  ↓
Create Branch
  ↓
Develop
  ↓
Test
  ↓
Commit
  ↓
Push
  ↓
Pull Request → main
  ↓
Review
  ↓
Changes if required
  ↓
Approval
  ↓
Merge
  ↓
Update Local Repository
```

## Important Rules

* Do not work directly on `main`.
* Create a branch for each task or issue.
* Keep changes focused on the issue.
* Test your changes before opening a Pull Request.
* Do not commit secrets or credentials.
* Link Pull Requests to their corresponding issues.
* Keep your branch synchronized with the latest `main` when necessary.
* Follow the project's Definition of Done before requesting final review.

## Further Reading

**Creating a Branch**
https://github.com/rbijo/ace.app/wiki/Creating-a-Branch

**Definition of Done**
https://github.com/rbijo/ace.app/wiki/Definition-of-Done

**GitHub Labels**
https://github.com/rbijo/ace.app/wiki/GitHub-Labels

**Pull Requests**
https://github.com/rbijo/ace.app/wiki/Pull-Requests
