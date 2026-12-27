---
name: docsure-rules
description: Rules for building and testing DocSure. Use for any code change.
---
- Use only fake sample documents.
- Validate every model response against a schema.
- Never invent scheme rules; cite the rules file.
- Keep API keys server-side and out of git.
- On a 429 error, wait and retry, then show a clear message.
- After each feature, test the sample case in the browser.
