# AI Development

AI features in ACE are different from ordinary application logic because they may involve probabilistic outputs, provider costs, latency, privacy concerns, and evaluation requirements.

Changes should consider:

- Model selection
- Prompt changes
- Structured outputs
- Tool calling
- Validation
- Hallucinations
- Cost
- Latency
- Evaluation
- Reproducibility
- Fallback behavior

AI PRs should document:

```markdown
## Model Change

Model:
Purpose:
Expected behavior:
Evaluation performed:
Cost considerations:
```

Deterministic business rules should not unnecessarily be delegated to the LLM. Use ordinary application logic for rules that need consistent behavior, such as date validation, permission checks, and database constraints.

Current: ACE AI infrastructure is planned and should not be described as implemented until the related issues are complete.
