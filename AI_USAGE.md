# AI Usage Log and Guardrails

| Tool | Used for | Human validation |
|---|---|---|
| ChatGPT | Architecture and scenario brainstorming | Reviewed and implemented manually |
| OpenAI API | Structured test-case generation | Reviewed before becoming regression coverage |
| OpenAI API | Failure classification and next-action suggestion | Human decides changes |

AI output is a suggestion, not a source of truth. The Failure Explainer never auto-edits tests. API keys remain in `.env` and are not committed.
