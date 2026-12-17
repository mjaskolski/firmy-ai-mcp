# firmy.ai MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mjaskolski-firmy-ai-mcp-004bef04/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mjaskolski-firmy-ai-mcp-004bef04)

Polish company and corporate-officer registers, as tools your AI agent can call directly.

Query over 2.4M Polish entities across KRS, CEIDG, the Ministry of Finance VAT white list, EU VIES, KRZ insolvency notices, KNF public warnings, EU/MSWiA sanctions lists, BZP/TED public procurement awards, GPW/NewConnect listings, and financial statements — directly from Claude, ChatGPT, Cursor, Codex, or any Streamable HTTP MCP client. **Read-only, free, no account, no API key.**

Published in the official MCP Registry as [`ai.firmy/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.firmy) and live on [Glama](https://glama.ai/mcp/connectors/ai.firmy/mcp).

## Connect

A remote Streamable HTTP MCP endpoint — nothing to install, nothing to host locally.

```bash
claude mcp add --transport http firmy https://firmy.ai/mcp
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "firmy": {
      "type": "http",
      "url": "https://firmy.ai/mcp"
    }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.firmy]
url = "https://firmy.ai/mcp"
```

Any client supporting Streamable HTTP MCP (including ChatGPT connectors and Cline) connects directly to `https://firmy.ai/mcp`.

## Tools (8 read-only tools)

| Tool | Purpose |
|---|---|
| `search_companies` | Search Polish KRS companies and CEIDG sole proprietorships by name, NIP, KRS, REGON, city, or PKD code. |
| `get_company` | Full company dossier: KRS registry facts, VAT white list, VIES, KRZ insolvency, KNF warnings, sanctions, GPW/NewConnect, BZP/TED tenders, and financial statements. |
| `search_persons` | Search corporate officers (management boards, supervisory boards, proxies, shareholders) in KRS — professional register roles only, no PESEL/home address/phone/email. |
| `get_person` | Officer profile with current and past KRS board/supervisory roles and linked entities. |
| `list_companies` | Filtered company lists by PKD industry, voivodeship, city, legal form, revenue band, and registry signals. |
| `rank_companies` | Polish company rankings by revenue, net profit, EBITDA, assets, payroll, public tenders, and corporate groups. |
| `refresh_company` | Refresh a company record against official public KRS sources. |
| `get_account` | Check current anonymous session status and rate limits. |

## Machine-Readable Discovery

- **Endpoint & browser docs:** https://firmy.ai/mcp
- **SEP-1649 Server Card:** https://firmy.ai/.well-known/mcp/server-card.json
- **AI Catalog:** https://firmy.ai/.well-known/ai-catalog.json
- **Agent Skills Index:** https://firmy.ai/.well-known/agent-skills/index.json
- **llms.txt:** https://firmy.ai/llms.txt

Published by [Wondel.ai sp. z o.o.](https://wondel.ai) (Warsaw, Poland) · Contact: kontakt@firmy.ai
