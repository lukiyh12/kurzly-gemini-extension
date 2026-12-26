# Kurzly Gemini CLI Extension

Connect Gemini CLI to your [Kurzly](https://kurzly.net) case workspace using scoped OAuth 2.1 (`PKCE S256`).

## Install

```bash
gemini extensions install https://github.com/lukiyh12/kurzly-gemini-extension
```

Then run `/mcp auth kurzly` inside Gemini CLI to sign in and choose which scopes to grant.

- **Remote MCP URL:** `https://kurzly.net/api/mcp`
- **Setup guide:** https://kurzly.net/mcp
- **Operator:** LegAI Assistant, Inc. (`support@kurzly.net`)
- **Tools (14):** `ping`, `whoami_cases_summary`, `list_my_cases`, `get_case_overview`, `list_case_timeline`, `get_case_brief`, `get_lawyer_share_link`, `search_case_evidence`, `get_evidence_item`, `get_evidence_excerpt`, `stage_evidence_upload` *(opt-in)*, `upsert_case_summary` *(opt-in)*, `upsert_timeline_events` *(opt-in)*, `upsert_lawyer_brief` *(opt-in)*.

Kurzly is not a law firm and does not provide legal advice or predict case outcomes. Verify outputs against the underlying evidence and with a licensed attorney.
