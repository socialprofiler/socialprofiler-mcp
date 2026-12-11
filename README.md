<p align="center"><img src="logo.png" width="96" alt="Socialprofiler logo"></p>

# Socialprofiler MCP server

Insights and icebreakers for every CRM contact, right inside your AI assistant.

Socialprofiler is a hosted remote [MCP](https://modelcontextprotocol.io) server. Give your assistant a name, company, city or phone number: Socialprofiler finds the matching person, lets you confirm the right accounts, and builds a report from their public Instagram, Facebook, TikTok and X activity: an executive summary, interests, conversation starters and topics to avoid. Use it to prepare for meetings, personalise outreach and enrich records in HubSpot, Salesforce, Attio or any CRM your agent can reach.

This repository holds documentation and setup instructions only. The server is operated by Socialprofiler, Inc.; there is nothing to install or run locally.

| | |
|---|---|
| Endpoint | `https://mcp.socialprofiler.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1: authorization code with PKCE (S256), dynamic client registration, scope `search` |
| MCP Registry | `com.socialprofiler.mcp/socialprofiler` |
| Requirements | An active [Socialprofiler subscription](https://dashboard.socialprofiler.com/login?state=signUp&source=mcp) |
| Availability | United States only. Not available in the EU, EEA, UK or Russia |

## Connect

Your client opens a Socialprofiler sign-in page the first time you use the server. No API key is needed.

**Claude (web and desktop):** Settings → Connectors → Add custom connector, then paste `https://mcp.socialprofiler.com/mcp`.

**Claude Code:**

```sh
claude mcp add --transport http socialprofiler https://mcp.socialprofiler.com/mcp
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "socialprofiler": {
      "type": "http",
      "url": "https://mcp.socialprofiler.com/mcp"
    }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "socialprofiler": {
      "url": "https://mcp.socialprofiler.com/mcp"
    }
  }
}
```

**Other clients:** any MCP client that supports remote Streamable HTTP servers with OAuth can connect to the same URL.

## Core tools

Your client lists the full set after you connect.

| Tool | What it does | Cost |
|---|---|---|
| `whoami` | Connected account, plan and remaining credits | free |
| `parse_query` | Splits free text into search fields | free |
| `search_people` | Finds a person by name, username, phone, location or workplace | 1 search (refinements are free) |
| `pick_account` / `unpick_account` | Confirm or undo the right social account | free |
| `lookup_handle` | Checks a handle you supply | free |
| `search_history` / `get_search` | Previous searches and their state | free |
| `buy_report` | Requests a report; asks you to confirm before spending | 1 report credit |
| `report_status` | Shows whether a report is ready | free |
| `get_report` / `get_summary` | Report sections and the executive summary | included in the report |
| `conversation_starters` | Icebreakers based on public interests | included in the report |
| `ask_report_agent` | Free-form question about a report | included in the report |

Prompts: `prepare_meeting`, `write_first_message`, `enrich_crm_record`.

Searches and refinements never buy anything on their own. A report costs one credit and is bought only after you confirm. No tool writes to third-party systems.

## Example prompts

- Enrich this CRM contact: Jane Doe, Acme Corp. Give me a summary, icebreakers and topics to avoid.
- Find Jane Doe in Austin, TX and tell me who she is.
- Prepare me for a meeting with Jane Doe from Acme Corp tomorrow.

## Data and compliance

Socialprofiler works with publicly available social media data. People who [opted out](https://socialprofiler.com/opt-out) are excluded. Socialprofiler is not a consumer reporting agency as defined by the FCRA; do not use it for employment, credit, tenant or other FCRA-regulated screening.

- [Documentation](https://dashboard.socialprofiler.com/docs/guides/mcp/)
- [Privacy policy](https://socialprofiler.com/info/privacy-policy)
- [Terms of service](https://socialprofiler.com/info/terms-of-service)

## Support

- Support: support@socialprofiler.com
- Security issues: support@socialprofiler.com
- Privacy: privacy@socialprofiler.com

Socialprofiler, Inc., 100 Spectrum Center Dr Suite 900, Irvine, CA 92618
