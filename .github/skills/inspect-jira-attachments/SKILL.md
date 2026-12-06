---
name: inspect-jira-attachments
description: Safely download and inspect Jira issue attachments (screenshots, logs, HAR files) via the Jira MCP. Use when a ticket references attachments.
---
# Inspect Jira Attachments

1. **NEVER** use unauthenticated web fetch on Jira URLs; it fails and may leak links. Use the Atlassian (Jira) MCP attachment tools only.
2. Download attachments into `.tmp/jira/<ISSUE-KEY>/` (git-ignored). Never commit them.
3. Screenshots/images: open and analyze with multimodal vision; describe visible errors, UI state, and text.
4. Large `.log` / `.har` / `.json` files: do **not** load them whole into context. Search selectively with `grep` for error patterns (`ERROR`, `Exception`, `"status": 5`, timestamps, request IDs), then view only narrow line ranges.
5. Summarize findings with file name and line references, and note any PII; redact it in reports.
6. Clean up `.tmp/jira/<ISSUE-KEY>/` when finished if requested.
