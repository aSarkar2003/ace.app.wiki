# AI Model Hosting

ACE may support several AI hosting approaches over time.

Initial external API approach:

```text
ACE Backend
     ↓
External AI API
```

Service abstraction approach:

```text
ACE Backend
     ↓
ACE AI Service
     ↓
Hosted Model
```

Possible future self-hosted approach:

```text
ACE Backend
     ↓
Self Hosted Model
```

Options to evaluate:

- API providers
- Hugging Face
- RunPod
- Google Cloud
- Other GPU providers
- Self hosted inference

Recommended initial strategy: use external API inference unless measured usage, privacy requirements, latency needs, or cost data justify dedicated model hosting.

Current: AI model hosting decisions are planned research work, not an implemented deployment.
