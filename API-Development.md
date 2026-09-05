# API Development

ACE API work should be contract-first and documented.

Consider:

- API contracts
- Request validation
- Response schemas
- Error handling
- Authentication
- API versioning
- Documentation
- Backward compatibility

Every significant API change must include:

- Implementation
- Tests
- Documentation

Recommended project policy: avoid changing response shapes casually once frontend or external consumers depend on them.
