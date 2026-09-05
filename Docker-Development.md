# Docker Development

Docker is planned for reproducible ACE development and deployment environments.

Docker may be used for:

- Application containers
- Database container
- Worker containers
- Optional model service
- Docker Compose

Important distinction:

```text
Docker = packaging / environment
GPU = compute
Model weights = model data
```

Docker does not eliminate the cost of GPU based AI inference. If ACE uses dedicated hosted models, compute cost and capacity must still be planned.

Current: Docker support is planned and should be treated as not yet implemented until the related issues are complete.
