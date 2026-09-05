# Development Environment

ACE is currently in **Planning / Foundation**. Treat local environment details as planned unless the relevant files exist in the repository.

## Local Development

Local development should be reproducible and documented. Contributors should use the repository README and issue-specific notes as the source of truth once setup files are added.

## Environment Variables

ACE should use `.env` for local values and `.env.example` to document required variables without secrets.

Safe example:

```env
DATABASE_URL=
AI_API_KEY=
PORT=
NODE_ENV=development
```

Never commit:

- API keys
- Passwords
- Tokens
- Private student documents
- Database credentials

Secrets belong in local `.env` files, deployment secret stores, or GitHub Actions secrets. They do not belong in commits, issue comments, screenshots, logs, or Pull Request descriptions.

## Docker and Database

Planned: ACE will use Docker for repeatable local services such as the backend, frontend, database, workers, and optional model services. Docker configuration is not current until the related Docker issues are implemented.

## AI API Keys

Planned: AI integrations may need provider API keys. These keys must be treated as secrets and validated through configuration, not hard-coded.

## Local Ports

Recommended project policy: document local ports in `.env.example` and the README once services exist. Avoid changing default ports casually because contributors rely on stable setup instructions.

## Development Versus Production

Development configuration may favor fast feedback and local services. Production configuration must favor secret safety, logging, health checks, constrained permissions, and controlled deployment.
