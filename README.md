# Model Context Protocol (MCP) Servers Registry: Transport, Auth & Clients (2026 Dataset)

Structured MIT-licensed CSV + JSON catalog of **132 verified Model Context Protocol (MCP) servers** with transport type (`stdio`, `sse`, `streamable-http`), launch command, authentication requirements, permission scopes, supported clients (Claude Desktop, Cursor, Windsurf, VS Code), and official repository links.

- **Interactive MCP Config Composer & Directory:** [MCPDock Server Registry](https://mcpdock.windseed.app/?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=mcp-servers-registry-transport-auth-2026-dataset)
- **Files:** `data/mcp-servers-2026.csv` and `data/mcp-servers-2026.json`
- **Last Verified:** December 2026 (informational reference catalog; always review permissions and source repositories before connecting MCP servers)

## Quick Preview (First 15 of 132 MCP Servers)

| MCP Server | Category | Maintainer | Transport | Auth Required | Permission Scope |
| --- | --- | --- | --- | --- | --- |
| [GitHub Official MCP](https://github.com/github/github-mcp-server) | dev-git | official | `streamable-http` | api-key | read-write |
| [GitLab MCP Server](https://github.com/modelcontextprotocol/servers-archived) | dev-git | official | `stdio` | api-key | read-write |
| [Linear Official MCP](https://github.com/linear/linear) | dev-git | official | `streamable-http` | oauth | read-write |
| [Atlassian Jira & Confluence MCP](https://github.com/atlassian/atlassian-mcp-server) | dev-git | official | `streamable-http` | oauth | read-write |
| [Sentry Official MCP](https://github.com/getsentry/sentry-mcp) | dev-git | official | `streamable-http` | oauth | read-only |
| [Context7 Live Docs MCP](https://github.com/upstash/context7) | dev-git | official | `stdio` | none | read-only |
| [JetBrains IDE MCP](https://github.com/JetBrains/mcp-jetbrains) | dev-git | official | `stdio` | none | read-write |
| [Git Local Reference MCP](https://github.com/modelcontextprotocol/servers) | dev-git | official | `stdio` | none | read-write |
| [PostgreSQL Reference MCP](https://github.com/crystaldba/postgres-mcp) | databases | official | `stdio` | api-key | read-only |
| [SQLite MCP Server](https://github.com/modelcontextprotocol/servers-archived) | databases | official | `stdio` | none | read-write |
| [Supabase Official MCP](https://github.com/supabase-community/supabase-mcp) | databases | official | `stdio` | api-key | read-write |
| [Neon Serverless Postgres MCP](https://github.com/neondatabase/mcp-server-neon) | databases | official | `streamable-http` | api-key | read-write |
| [MongoDB Official MCP](https://github.com/mongodb-js/mongodb-mcp-server) | databases | official | `stdio` | api-key | read-only |
| [Redis Official MCP](https://github.com/redis/mcp-redis) | databases | official | `stdio` | api-key | read-write |
| [ClickHouse Official MCP](https://github.com/ClickHouse/mcp-clickhouse) | databases | official | `stdio` | api-key | read-only |

## Quick Usage

### Python
```python
import json
servers = json.load(open("data/mcp-servers-2026.json"))["items"]
official = [s["name"] for s in servers if s.get("maintainerType") == "official"]
print(f"Official MCP servers: {len(official)}")
```

## Related Commercial SaaS & App Research Datasets (WindSeed)

- **500 Verified Paid Micro-SaaS & Extensions CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/niche-database?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=mcp-servers-registry-transport-auth-2026-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **300 Verified Paid Chrome Extensions & US iOS Apps CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/app-niches-database?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=mcp-servers-registry-transport-auth-2026-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **WindSeed All-Access Pro (128+ Local Tools + Both 2026 Datasets):** [View Plans](https://windseed.app/pricing?from=mcp-dock-dir) — `$19/mo` or `$99/yr` (`$74.25` first year with `WELCOME25`)

## License

MIT License.
