# Deployment

ACE deployment is planned. Do not state that a production platform is live until it actually exists.

Eventual deployment architecture may look like:

```text
GitHub
  ↓
GitHub Actions
  ↓
Docker Build
  ↓
Container Registry
  ↓
Hosting Platform
  ↓
ACE Web Application
```

Candidate platforms:

- Railway
- Render
- Google Cloud Run
- Fly.io
- DigitalOcean
- AWS

The selected platform may change after research, cost analysis, and operational testing.
