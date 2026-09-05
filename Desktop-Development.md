# Desktop Development

Desktop support is future work for ACE.

Potential technologies:

- Tauri
- Electron

Planned architecture:

```text
Desktop Client
      ↓
ACE API
      ↓
ACE Backend
      ↓
Database + AI
```

The desktop application should reuse the existing web frontend and backend APIs rather than duplicating business logic. This keeps feature behavior consistent across web and desktop clients.

Current: desktop support is not yet implemented.
