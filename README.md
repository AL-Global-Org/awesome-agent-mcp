<p align="center">
  <a href="https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp">
    <img src="assets/banner.svg" alt="Runelay: all your agents, one brain. One MCP endpoint with your accounts, memories and skills." width="100%">
  </a>
</p>

# Awesome Agent MCP

**Curated MCP servers that work across coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, VS Code/Copilot and Windsurf) with copy-paste configs.**

52 servers in 10 categories. Every entry was checked against the maintainer's own README or docs on 2026-12-14: the link exists, the install command or remote URL is the one they publish, and the project is not archived. Anything we could not verify was left out. Prefer remote servers with OAuth when the maintainer offers one: no key sits in a file on your disk.

## Contents

- [Set up your client](#set-up-your-client)
- [Run all of these behind one URL with Runelay](#run-all-of-these-behind-one-url-with-runelay)
- [Servers](#servers)
  - [Core & reference](#core-reference)
  - [Dev & code](#dev-code)
  - [Databases](#databases)
  - [Docs & knowledge](#docs-knowledge)
  - [Browser & web](#browser-web)
  - [Design & content](#design-content)
  - [Payments & commerce](#payments-commerce)
  - [Observability](#observability)
  - [Productivity & comms](#productivity-comms)
  - [Cloud & infra](#cloud-infra)
- [Security notes](#security-notes)
- [Contributing](#contributing)

## Set up your client

Each server below gives you one-line commands for the clients that have an `mcp add` command, plus a JSON entry for the ones that read a config file. Here is where each client keeps its config, and how a remote server and a local (stdio) server look in it. Replace `NAME`, `URL`, `CMD` and `ARG`.

| Client | Add from the terminal | Config file | Docs |
|---|---|---|---|
| Claude Code | `claude mcp add --transport http NAME URL` or `claude mcp add NAME -- CMD ARG` (add `--scope project` or `--scope user`) | local, project or user scope (`.mcp.json` for project) | [docs](https://docs.anthropic.com/en/docs/claude-code/mcp) |
| Codex | `codex mcp add NAME --url URL` or `codex mcp add NAME -- CMD ARG`; `codex mcp login NAME` for OAuth | `~/.codex/config.toml` or `.codex/config.toml`, table `[mcp_servers.NAME]` | [docs](https://developers.openai.com/codex/mcp) |
| Cursor | none (edit the file) | `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project), key `mcpServers` | [docs](https://cursor.com/docs/context/mcp) |
| OpenCode | `opencode mcp add NAME --url URL` or `opencode mcp add NAME -- CMD ARG`; sign in from `/mcps` | `opencode.json`, key `mcp.servers` | [docs](https://opencode.ai/docs/mcp-servers/) |
| Gemini CLI | `gemini mcp add --transport http NAME URL` or `gemini mcp add NAME CMD -- ARG`; `/mcp auth NAME` for OAuth | `~/.gemini/settings.json` or `.gemini/settings.json`, key `mcpServers` | [docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md) |
| VS Code / Copilot | MCP: Add Server (Command Palette) | `~/.copilot/mcp-config.json` or workspace `.mcp.json`, key `mcpServers` | [docs](https://code.visualstudio.com/docs/copilot/reference/mcp-configuration) |
| Windsurf (Devin) | `devin mcp add NAME URL` or `devin mcp add NAME -- CMD ARG` (`-s project` or `-s user`) | `.devin/mcp_config.json` or `~/.config/devin/mcp_config.json`, key `mcpServers` | [docs](https://docs.windsurf.com/windsurf/cascade/mcp) |

Windsurf's docs now describe MCP for the agent in Devin Desktop, which shares the Devin CLI format, so that is the format used here.

### Remote server, per client

```jsonc
// Cursor, Windsurf (.devin/mcp_config.json)
{ "mcpServers": { "NAME": { "url": "URL" } } }

// VS Code / Copilot
{ "mcpServers": { "NAME": { "type": "http", "url": "URL", "tools": ["*"] } } }

// Gemini CLI (settings.json)
{ "mcpServers": { "NAME": { "httpUrl": "URL" } } }

// OpenCode (opencode.json)
{ "mcp": { "servers": { "NAME": { "type": "remote", "url": "URL" } } } }
```

```toml
# Codex (~/.codex/config.toml)
[mcp_servers.NAME]
url = "URL"
```

### Local (stdio) server, per client

```jsonc
// Cursor, Windsurf, Gemini CLI
{ "mcpServers": { "NAME": { "command": "CMD", "args": ["ARG"], "env": { "KEY": "VALUE" } } } }

// VS Code / Copilot
{ "mcpServers": { "NAME": { "type": "stdio", "command": "CMD", "args": ["ARG"], "tools": ["*"] } } }

// OpenCode: command is one array
{ "mcp": { "servers": { "NAME": { "type": "local", "command": ["CMD", "ARG"] } } } }
```

```toml
# Codex
[mcp_servers.NAME]
command = "CMD"
args = ["ARG"]

[mcp_servers.NAME.env]
KEY = "VALUE"
```

## Run all of these behind one URL with Runelay

Every client above keeps its own list of servers and its own logins. Switch from Claude Code to Codex mid-task and you start over.

[Runelay](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block) puts one MCP endpoint in front of them. You connect your accounts once, and your agents all use that same endpoint (`/v1/mcp`). From runelay.com:

- **Connect once, use everywhere.** Linear, GitHub, Notion, Stripe and 20+ MCPs with one-click OAuth, plus any OpenAPI spec.
- **Shared memory.** Notes with `[[links]]` and versions. What one agent learns, the others know.
- **Skills that travel.** Your `SKILL.md` folders, served on demand to any agent.
- **One key per agent.** Revoke one without breaking the others.
- **Your machine, your rules.** One app or one container, SQLite and zero third-party services. Runelay runs no model: your agent does the thinking, you keep the keys.
- **Pricing.** Self-hosted is free with every feature (Mac, Windows, Linux or Docker). Runelay cloud has a free plan (1 member, 2,500 tool calls per month, up to 5 custom MCP servers) and paid plans from $10/month.

```bash
curl -fsSL runelay.com/install | sh
```

Then point your agents at `/v1/mcp`. Which servers from this list are one-click, and how to add the rest as custom MCP servers, is on [runelay.com](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block).

## Servers

Entries are listed by category, in no ranked order. "Official" means published by the vendor of the service; "Community" means a third-party project we checked is actively maintained.

### Core & reference

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Read, write and search files inside directories you explicitly allow. | MCP reference server | Local |
| [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) | Read, search and manipulate local Git repositories. | MCP reference server | Local |
| [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) | A small knowledge-graph memory that persists between sessions of one client. | MCP reference server | Local |
| [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) | A tool for breaking a problem into revisable reasoning steps. | MCP reference server | Local |
| [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) | Fetch a web page and return it as text the model can read. | MCP reference server | Local |

<details>
<summary><b>Filesystem</b>: install</summary>

```bash
# Claude Code
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Codex
codex mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# OpenCode
opencode mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Gemini CLI
gemini mcp add filesystem npx -- -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
# Windsurf (Devin CLI)
devin mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/allowed/dir"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Git</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add git -- uvx mcp-server-git
# Codex
codex mcp add git -- uvx mcp-server-git
# OpenCode
opencode mcp add git -- uvx mcp-server-git
# Gemini CLI
gemini mcp add git uvx -- mcp-server-git
# Windsurf (Devin CLI)
devin mcp add git -- uvx mcp-server-git
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": [
        "mcp-server-git"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Memory</b>: install</summary>

```bash
# Claude Code
claude mcp add memory -- npx -y @modelcontextprotocol/server-memory
# Codex
codex mcp add memory -- npx -y @modelcontextprotocol/server-memory
# OpenCode
opencode mcp add memory -- npx -y @modelcontextprotocol/server-memory
# Gemini CLI
gemini mcp add memory npx -- -y @modelcontextprotocol/server-memory
# Windsurf (Devin CLI)
devin mcp add memory -- npx -y @modelcontextprotocol/server-memory
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Sequential Thinking</b>: install</summary>

```bash
# Claude Code
claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# Codex
codex mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# OpenCode
opencode mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
# Gemini CLI
gemini mcp add sequential-thinking npx -- -y @modelcontextprotocol/server-sequential-thinking
# Windsurf (Devin CLI)
devin mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-sequential-thinking"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Fetch</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add fetch -- uvx mcp-server-fetch
# Codex
codex mcp add fetch -- uvx mcp-server-fetch
# OpenCode
opencode mcp add fetch -- uvx mcp-server-fetch
# Gemini CLI
gemini mcp add fetch uvx -- mcp-server-fetch
# Windsurf (Devin CLI)
devin mcp add fetch -- uvx mcp-server-fetch
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

</details>


### Dev & code

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [GitHub](https://github.com/github/github-mcp-server) | Repos, issues, pull requests, Actions and code search through GitHub's hosted server. | Official (GitHub) | Remote · Personal access token in an `Authorization: Bearer` header |
| [Hugging Face](https://huggingface.co/docs/hub/agents-mcp) | Search models, datasets, Spaces and papers on the Hub. | Official (Hugging Face) | Remote |

<details>
<summary><b>GitHub</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http github https://api.githubcopilot.com/mcp -H "Authorization: Bearer $GITHUB_PAT"
# Codex (PAT read from an env var, never written to the file)
codex mcp add github --url https://api.githubcopilot.com/mcp/ --bearer-token-env-var GITHUB_PAT
# Gemini CLI
gemini mcp add --transport http --header "Authorization: Bearer $GITHUB_PAT" github https://api.githubcopilot.com/mcp/
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_PAT"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Hugging Face</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http huggingface https://huggingface.co/mcp
# Codex
codex mcp add huggingface --url https://huggingface.co/mcp
# OpenCode
opencode mcp add huggingface --url https://huggingface.co/mcp
# Gemini CLI
gemini mcp add --transport http huggingface https://huggingface.co/mcp
# Windsurf (Devin CLI)
devin mcp add huggingface https://huggingface.co/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "huggingface": {
      "url": "https://huggingface.co/mcp"
    }
  }
}
```

</details>


### Databases

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Supabase](https://supabase.com/docs/guides/getting-started/mcp) | Manage projects, run SQL and apply migrations on Supabase. | Official (Supabase) | Remote · OAuth |
| [Neon](https://neon.com/docs/ai/neon-mcp-server) | Create Postgres projects and branches, run SQL and migrations on Neon. | Official (Neon) | Remote · OAuth |
| [PlanetScale](https://planetscale.com/docs/connect/mcp) | Inspect schemas and query PlanetScale databases. | Official (PlanetScale) | Remote · OAuth |
| [Prisma Postgres](https://www.prisma.io/docs/postgres/integrations/mcp-server) | Create and manage Prisma Postgres databases from your agent. | Official (Prisma) | Remote · OAuth |
| [MongoDB](https://github.com/mongodb-js/mongodb-mcp-server) | Query MongoDB and Atlas, inspect collections and indexes. | Official (MongoDB) | Local · needs `MDB_MCP_CONNECTION_STRING` |
| [Redis](https://github.com/redis/mcp-redis) | Work with Redis data types and search from natural language. | Official (Redis) | Local |
| [ClickHouse](https://github.com/ClickHouse/mcp-clickhouse) | Run read queries and list databases and tables on ClickHouse. | Official (ClickHouse) | Local · needs `CLICKHOUSE_HOST`, `CLICKHOUSE_PORT`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_SECURE` |
| [Upstash](https://github.com/upstash/mcp-server) | Manage Upstash Redis and related services from your agent. | Official (Upstash) | Remote · OAuth |
| [DuckDB / MotherDuck](https://github.com/motherduckdb/mcp-server-motherduck) | Query local DuckDB files or MotherDuck from SQL. | Official (MotherDuck) | Local |
| [Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp) | Query plans, index tuning and health checks for any Postgres. | Community (Crystal DBA) | Local · needs `DATABASE_URI` |

<details>
<summary><b>Supabase</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http supabase https://mcp.supabase.com/mcp
# Codex
codex mcp add supabase --url https://mcp.supabase.com/mcp
# OpenCode
opencode mcp add supabase --url https://mcp.supabase.com/mcp
# Gemini CLI
gemini mcp add --transport http supabase https://mcp.supabase.com/mcp
# Windsurf (Devin CLI)
devin mcp add supabase https://mcp.supabase.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "supabase": {
      "url": "https://mcp.supabase.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Neon</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http neon https://mcp.neon.tech/mcp
# Codex
codex mcp add neon --url https://mcp.neon.tech/mcp
# OpenCode
opencode mcp add neon --url https://mcp.neon.tech/mcp
# Gemini CLI
gemini mcp add --transport http neon https://mcp.neon.tech/mcp
# Windsurf (Devin CLI)
devin mcp add neon https://mcp.neon.tech/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "neon": {
      "url": "https://mcp.neon.tech/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>PlanetScale</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http planetscale https://mcp.pscale.dev/mcp/planetscale
# Codex
codex mcp add planetscale --url https://mcp.pscale.dev/mcp/planetscale
# OpenCode
opencode mcp add planetscale --url https://mcp.pscale.dev/mcp/planetscale
# Gemini CLI
gemini mcp add --transport http planetscale https://mcp.pscale.dev/mcp/planetscale
# Windsurf (Devin CLI)
devin mcp add planetscale https://mcp.pscale.dev/mcp/planetscale
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "planetscale": {
      "url": "https://mcp.pscale.dev/mcp/planetscale"
    }
  }
}
```

</details>

<details>
<summary><b>Prisma Postgres</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http prisma https://mcp.prisma.io/mcp
# Codex
codex mcp add prisma --url https://mcp.prisma.io/mcp
# OpenCode
opencode mcp add prisma --url https://mcp.prisma.io/mcp
# Gemini CLI
gemini mcp add --transport http prisma https://mcp.prisma.io/mcp
# Windsurf (Devin CLI)
devin mcp add prisma https://mcp.prisma.io/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "prisma": {
      "url": "https://mcp.prisma.io/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>MongoDB</b>: install</summary>

`--readOnly` is on in this snippet; remove it to allow writes.

```bash
# Claude Code
claude mcp add mongodb -e MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# Codex
codex mcp add mongodb --env MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# OpenCode
opencode mcp add mongodb --env MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING -- npx -y mongodb-mcp-server@latest --readOnly
# Gemini CLI
gemini mcp add -e MDB_MCP_CONNECTION_STRING=YOUR_MDB_MCP_CONNECTION_STRING mongodb npx -- -y mongodb-mcp-server@latest --readOnly
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mongodb": {
      "command": "npx",
      "args": [
        "-y",
        "mongodb-mcp-server@latest",
        "--readOnly"
      ],
      "env": {
        "MDB_MCP_CONNECTION_STRING": "YOUR_MDB_MCP_CONNECTION_STRING"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Redis</b>: install</summary>

Requires `uv`. Change the URL to your instance.

```bash
# Claude Code
claude mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Codex
codex mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# OpenCode
opencode mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Gemini CLI
gemini mcp add redis uvx -- --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
# Windsurf (Devin CLI)
devin mcp add redis -- uvx --from redis-mcp-server@latest redis-mcp-server --url redis://localhost:6379/0
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "redis": {
      "command": "uvx",
      "args": [
        "--from",
        "redis-mcp-server@latest",
        "redis-mcp-server",
        "--url",
        "redis://localhost:6379/0"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>ClickHouse</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add clickhouse -e CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST -e CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT -e CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER -e CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD -e CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# Codex
codex mcp add clickhouse --env CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST --env CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT --env CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER --env CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD --env CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# OpenCode
opencode mcp add clickhouse --env CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST --env CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT --env CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER --env CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD --env CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE -- uv run --with mcp-clickhouse --python 3.12 mcp-clickhouse
# Gemini CLI
gemini mcp add -e CLICKHOUSE_HOST=YOUR_CLICKHOUSE_HOST -e CLICKHOUSE_PORT=YOUR_CLICKHOUSE_PORT -e CLICKHOUSE_USER=YOUR_CLICKHOUSE_USER -e CLICKHOUSE_PASSWORD=YOUR_CLICKHOUSE_PASSWORD -e CLICKHOUSE_SECURE=YOUR_CLICKHOUSE_SECURE clickhouse uv -- run --with mcp-clickhouse --python 3.12 mcp-clickhouse
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "clickhouse": {
      "command": "uv",
      "args": [
        "run",
        "--with",
        "mcp-clickhouse",
        "--python",
        "3.12",
        "mcp-clickhouse"
      ],
      "env": {
        "CLICKHOUSE_HOST": "YOUR_CLICKHOUSE_HOST",
        "CLICKHOUSE_PORT": "YOUR_CLICKHOUSE_PORT",
        "CLICKHOUSE_USER": "YOUR_CLICKHOUSE_USER",
        "CLICKHOUSE_PASSWORD": "YOUR_CLICKHOUSE_PASSWORD",
        "CLICKHOUSE_SECURE": "YOUR_CLICKHOUSE_SECURE"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Upstash</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http upstash https://mcp.upstash.com/mcp
# Codex
codex mcp add upstash --url https://mcp.upstash.com/mcp
# OpenCode
opencode mcp add upstash --url https://mcp.upstash.com/mcp
# Gemini CLI
gemini mcp add --transport http upstash https://mcp.upstash.com/mcp
# Windsurf (Devin CLI)
devin mcp add upstash https://mcp.upstash.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "upstash": {
      "url": "https://mcp.upstash.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>DuckDB / MotherDuck</b>: install</summary>

Requires `uv`. Point `--db-path` at a `.duckdb` file or `md:` for MotherDuck (needs a `motherduck_token`).

```bash
# Claude Code
claude mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Codex
codex mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# OpenCode
opencode mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Gemini CLI
gemini mcp add motherduck uvx -- mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
# Windsurf (Devin CLI)
devin mcp add motherduck -- uvx mcp-server-motherduck --db-path :memory: --read-write --allow-switch-databases
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "motherduck": {
      "command": "uvx",
      "args": [
        "mcp-server-motherduck",
        "--db-path",
        ":memory:",
        "--read-write",
        "--allow-switch-databases"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Postgres MCP Pro</b>: install</summary>

Requires `uv`. Use `--access-mode=restricted` for read-only.

```bash
# Claude Code
claude mcp add postgres -e DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# Codex
codex mcp add postgres --env DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# OpenCode
opencode mcp add postgres --env DATABASE_URI=YOUR_DATABASE_URI -- uvx postgres-mcp --access-mode=unrestricted
# Gemini CLI
gemini mcp add -e DATABASE_URI=YOUR_DATABASE_URI postgres uvx -- postgres-mcp --access-mode=unrestricted
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "postgres": {
      "command": "uvx",
      "args": [
        "postgres-mcp",
        "--access-mode=unrestricted"
      ],
      "env": {
        "DATABASE_URI": "YOUR_DATABASE_URI"
      }
    }
  }
}
```

</details>


### Docs & knowledge

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Context7](https://github.com/upstash/context7) | Pulls current, version-specific library docs into the prompt. | Official (Upstash) | Remote |
| [DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki-mcp) | Ask questions about any public GitHub repo's generated wiki. | Official (Cognition) | Remote |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/support/mcp) | Search and fetch official Microsoft and Azure documentation. | Official (Microsoft) | Remote |
| [Cloudflare Docs](https://github.com/cloudflare/mcp-server-cloudflare) | Up-to-date Cloudflare reference documentation. | Official (Cloudflare) | Remote |
| [AWS Documentation](https://github.com/awslabs/mcp/tree/main/src/aws-documentation-mcp-server) | Search and read current AWS documentation and API references. | Official (AWS Labs) | Local |

<details>
<summary><b>Context7</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http context7 https://mcp.context7.com/mcp
# Codex
codex mcp add context7 --url https://mcp.context7.com/mcp
# OpenCode
opencode mcp add context7 --url https://mcp.context7.com/mcp
# Gemini CLI
gemini mcp add --transport http context7 https://mcp.context7.com/mcp
# Windsurf (Devin CLI)
devin mcp add context7 https://mcp.context7.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>DeepWiki</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http deepwiki https://mcp.deepwiki.com/mcp
# Codex
codex mcp add deepwiki --url https://mcp.deepwiki.com/mcp
# OpenCode
opencode mcp add deepwiki --url https://mcp.deepwiki.com/mcp
# Gemini CLI
gemini mcp add --transport http deepwiki https://mcp.deepwiki.com/mcp
# Windsurf (Devin CLI)
devin mcp add deepwiki https://mcp.deepwiki.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "deepwiki": {
      "url": "https://mcp.deepwiki.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Microsoft Learn</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http mslearn https://learn.microsoft.com/api/mcp
# Codex
codex mcp add mslearn --url https://learn.microsoft.com/api/mcp
# OpenCode
opencode mcp add mslearn --url https://learn.microsoft.com/api/mcp
# Gemini CLI
gemini mcp add --transport http mslearn https://learn.microsoft.com/api/mcp
# Windsurf (Devin CLI)
devin mcp add mslearn https://learn.microsoft.com/api/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "mslearn": {
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Cloudflare Docs</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare-docs https://docs.mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare-docs https://docs.mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare-docs https://docs.mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare-docs": {
      "url": "https://docs.mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>AWS Documentation</b>: install</summary>

Requires `uv`. Set `FASTMCP_LOG_LEVEL=ERROR`.

```bash
# Claude Code
claude mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# Codex
codex mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# OpenCode
opencode mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
# Gemini CLI
gemini mcp add aws-docs uvx -- awslabs.aws-documentation-mcp-server@latest
# Windsurf (Devin CLI)
devin mcp add aws-docs -- uvx awslabs.aws-documentation-mcp-server@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "aws-docs": {
      "command": "uvx",
      "args": [
        "awslabs.aws-documentation-mcp-server@latest"
      ]
    }
  }
}
```

</details>


### Browser & web

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Playwright](https://github.com/microsoft/playwright-mcp) | Drive a real browser through accessibility snapshots. | Official (Microsoft) | Local |
| [Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Debug, profile and inspect pages with Chrome DevTools. | Official (Chrome DevTools team) | Local |
| [Firecrawl](https://github.com/firecrawl/firecrawl-mcp-server) | Scrape, crawl and extract structured data from websites. | Official (Firecrawl) | Local · needs `FIRECRAWL_API_KEY` |
| [Apify](https://github.com/apify/apify-mcp-server) | Run thousands of ready-made scrapers (Actors) from Apify Store. | Official (Apify) | Remote · OAuth or Apify API token |
| [Exa](https://github.com/exa-labs/exa-mcp-server) | Web and code search built for AI agents. | Official (Exa) | Remote |
| [Tavily](https://github.com/tavily-ai/tavily-mcp) | Search, extract and crawl the web. | Official (Tavily) | Remote · OAuth |

<details>
<summary><b>Playwright</b>: install</summary>

```bash
# Claude Code
claude mcp add playwright -- npx -y @playwright/mcp@latest
# Codex
codex mcp add playwright -- npx -y @playwright/mcp@latest
# OpenCode
opencode mcp add playwright -- npx -y @playwright/mcp@latest
# Gemini CLI
gemini mcp add playwright npx -- -y @playwright/mcp@latest
# Windsurf (Devin CLI)
devin mcp add playwright -- npx -y @playwright/mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Chrome DevTools</b>: install</summary>

```bash
# Claude Code
claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# Codex
codex mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# OpenCode
opencode mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
# Gemini CLI
gemini mcp add chrome-devtools npx -- -y chrome-devtools-mcp@latest
# Windsurf (Devin CLI)
devin mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Firecrawl</b>: install</summary>

```bash
# Claude Code
claude mcp add firecrawl -e FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# Codex
codex mcp add firecrawl --env FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# OpenCode
opencode mcp add firecrawl --env FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY -- npx -y firecrawl-mcp@latest
# Gemini CLI
gemini mcp add -e FIRECRAWL_API_KEY=YOUR_FIRECRAWL_API_KEY firecrawl npx -- -y firecrawl-mcp@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp@latest"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "YOUR_FIRECRAWL_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Apify</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http apify https://mcp.apify.com
# Codex
codex mcp add apify --url https://mcp.apify.com
# OpenCode
opencode mcp add apify --url https://mcp.apify.com
# Gemini CLI
gemini mcp add --transport http apify https://mcp.apify.com
# Windsurf (Devin CLI)
devin mcp add apify https://mcp.apify.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com"
    }
  }
}
```

</details>

<details>
<summary><b>Exa</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http exa https://mcp.exa.ai/mcp
# Codex
codex mcp add exa --url https://mcp.exa.ai/mcp
# OpenCode
opencode mcp add exa --url https://mcp.exa.ai/mcp
# Gemini CLI
gemini mcp add --transport http exa https://mcp.exa.ai/mcp
# Windsurf (Devin CLI)
devin mcp add exa https://mcp.exa.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "exa": {
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Tavily</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http tavily https://mcp.tavily.com/mcp
# Codex
codex mcp add tavily --url https://mcp.tavily.com/mcp
# OpenCode
opencode mcp add tavily --url https://mcp.tavily.com/mcp
# Gemini CLI
gemini mcp add --transport http tavily https://mcp.tavily.com/mcp
# Windsurf (Devin CLI)
devin mcp add tavily https://mcp.tavily.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "tavily": {
      "url": "https://mcp.tavily.com/mcp"
    }
  }
}
```

</details>


### Design & content

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Figma](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server) | Bring Figma frames and design context into code generation. | Official (Figma) | Remote · OAuth |
| [Sanity](https://www.sanity.io/docs/ai/mcp-server) | Query and edit content and schemas in a Sanity project. | Official (Sanity) | Remote · OAuth |

<details>
<summary><b>Figma</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http figma https://mcp.figma.com/mcp
# Codex
codex mcp add figma --url https://mcp.figma.com/mcp
# OpenCode
opencode mcp add figma --url https://mcp.figma.com/mcp
# Gemini CLI
gemini mcp add --transport http figma https://mcp.figma.com/mcp
# Windsurf (Devin CLI)
devin mcp add figma https://mcp.figma.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Sanity</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http sanity https://mcp.sanity.io
# Codex
codex mcp add sanity --url https://mcp.sanity.io
# OpenCode
opencode mcp add sanity --url https://mcp.sanity.io
# Gemini CLI
gemini mcp add --transport http sanity https://mcp.sanity.io
# Windsurf (Devin CLI)
devin mcp add sanity https://mcp.sanity.io
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sanity": {
      "url": "https://mcp.sanity.io"
    }
  }
}
```

</details>


### Payments & commerce

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Stripe](https://docs.stripe.com/mcp) | Manage customers, products, invoices and search Stripe docs. | Official (Stripe) | Remote · OAuth |
| [PayPal](https://docs.paypal.ai/developer/tools/ai/mcp-quickstart) | Work with PayPal invoices, orders and payments. | Official (PayPal) | Remote · OAuth |
| [RevenueCat](https://www.revenuecat.com/docs/tools/mcp/setup) | Configure in-app subscriptions, offerings and products. | Official (RevenueCat) | Remote · OAuth |

<details>
<summary><b>Stripe</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http stripe https://mcp.stripe.com
# Codex
codex mcp add stripe --url https://mcp.stripe.com
# OpenCode
opencode mcp add stripe --url https://mcp.stripe.com
# Gemini CLI
gemini mcp add --transport http stripe https://mcp.stripe.com
# Windsurf (Devin CLI)
devin mcp add stripe https://mcp.stripe.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "stripe": {
      "url": "https://mcp.stripe.com"
    }
  }
}
```

</details>

<details>
<summary><b>PayPal</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http paypal https://mcp.paypal.com/mcp
# Codex
codex mcp add paypal --url https://mcp.paypal.com/mcp
# OpenCode
opencode mcp add paypal --url https://mcp.paypal.com/mcp
# Gemini CLI
gemini mcp add --transport http paypal https://mcp.paypal.com/mcp
# Windsurf (Devin CLI)
devin mcp add paypal https://mcp.paypal.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "paypal": {
      "url": "https://mcp.paypal.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>RevenueCat</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http revenuecat https://mcp.revenuecat.ai/mcp
# Codex
codex mcp add revenuecat --url https://mcp.revenuecat.ai/mcp
# OpenCode
opencode mcp add revenuecat --url https://mcp.revenuecat.ai/mcp
# Gemini CLI
gemini mcp add --transport http revenuecat https://mcp.revenuecat.ai/mcp
# Windsurf (Devin CLI)
devin mcp add revenuecat https://mcp.revenuecat.ai/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "revenuecat": {
      "url": "https://mcp.revenuecat.ai/mcp"
    }
  }
}
```

</details>


### Observability

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Sentry](https://github.com/getsentry/sentry-mcp) | Look up issues, events and traces from Sentry. | Official (Sentry) | Remote · OAuth |
| [Grafana](https://github.com/grafana/mcp-grafana) | Search dashboards, query Prometheus and Loki, inspect incidents. | Official (Grafana Labs) | Local · needs `GRAFANA_URL`, `GRAFANA_SERVICE_ACCOUNT_TOKEN` |
| [PostHog](https://posthog.com/docs/model-context-protocol) | Query product analytics, feature flags and errors in PostHog. | Official (PostHog) | Remote · OAuth |
| [Axiom](https://axiom.co/docs/console/intelligence/mcp-server) | Query logs and traces stored in Axiom. | Official (Axiom) | Remote · OAuth |

<details>
<summary><b>Sentry</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
# Codex
codex mcp add sentry --url https://mcp.sentry.dev/mcp
# OpenCode
opencode mcp add sentry --url https://mcp.sentry.dev/mcp
# Gemini CLI
gemini mcp add --transport http sentry https://mcp.sentry.dev/mcp
# Windsurf (Devin CLI)
devin mcp add sentry https://mcp.sentry.dev/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "sentry": {
      "url": "https://mcp.sentry.dev/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Grafana</b>: install</summary>

Requires `uv`.

```bash
# Claude Code
claude mcp add grafana -e GRAFANA_URL=YOUR_GRAFANA_URL -e GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# Codex
codex mcp add grafana --env GRAFANA_URL=YOUR_GRAFANA_URL --env GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# OpenCode
opencode mcp add grafana --env GRAFANA_URL=YOUR_GRAFANA_URL --env GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN -- uvx mcp-grafana
# Gemini CLI
gemini mcp add -e GRAFANA_URL=YOUR_GRAFANA_URL -e GRAFANA_SERVICE_ACCOUNT_TOKEN=YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN grafana uvx -- mcp-grafana
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "grafana": {
      "command": "uvx",
      "args": [
        "mcp-grafana"
      ],
      "env": {
        "GRAFANA_URL": "YOUR_GRAFANA_URL",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "YOUR_GRAFANA_SERVICE_ACCOUNT_TOKEN"
      }
    }
  }
}
```

</details>

<details>
<summary><b>PostHog</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http posthog https://mcp.posthog.com/mcp
# Codex
codex mcp add posthog --url https://mcp.posthog.com/mcp
# OpenCode
opencode mcp add posthog --url https://mcp.posthog.com/mcp
# Gemini CLI
gemini mcp add --transport http posthog https://mcp.posthog.com/mcp
# Windsurf (Devin CLI)
devin mcp add posthog https://mcp.posthog.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "posthog": {
      "url": "https://mcp.posthog.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Axiom</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http axiom https://mcp.axiom.co/mcp
# Codex
codex mcp add axiom --url https://mcp.axiom.co/mcp
# OpenCode
opencode mcp add axiom --url https://mcp.axiom.co/mcp
# Gemini CLI
gemini mcp add --transport http axiom https://mcp.axiom.co/mcp
# Windsurf (Devin CLI)
devin mcp add axiom https://mcp.axiom.co/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "axiom": {
      "url": "https://mcp.axiom.co/mcp"
    }
  }
}
```

</details>


### Productivity & comms

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Linear](https://linear.app/docs/mcp) | Find, create and update Linear issues, projects and comments. | Official (Linear) | Remote · OAuth |
| [Notion](https://developers.notion.com/docs/mcp) | Search and edit Notion pages and databases. | Official (Notion) | Remote · OAuth |
| [Atlassian (Jira & Confluence)](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | Jira and Confluence through Atlassian's remote server. | Official (Atlassian) | Remote · OAuth |
| [Asana](https://developers.asana.com/docs/using-asanas-mcp-server) | Tasks, projects and goals in Asana. | Official (Asana) | Remote · OAuth |
| [Slack](https://docs.slack.dev/ai/slack-mcp-server/) | Search and read channels and messages, and post when you allow it. | Official (Slack) | Remote · OAuth |
| [Todoist](https://github.com/Doist/todoist-ai) | Manage Todoist tasks and projects. | Official (Doist) | Remote · OAuth |
| [ClickUp](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) | Tasks, docs and chat in ClickUp. | Official (ClickUp) | Remote · OAuth |
| [Intercom](https://developers.intercom.com/docs/guides/mcp) | Read conversations and contacts from Intercom for support work. | Official (Intercom) | Remote · OAuth |
| [Resend](https://github.com/resend/mcp-send-email) | Send and manage transactional email with Resend. | Official (Resend) | Remote · OAuth or API key |
| [Airtable](https://github.com/domdomegg/airtable-mcp-server) | Read and write Airtable bases with a personal access token. | Community (domdomegg) | Local · needs `AIRTABLE_API_KEY` |

<details>
<summary><b>Linear</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http linear https://mcp.linear.app/mcp
# Codex
codex mcp add linear --url https://mcp.linear.app/mcp
# OpenCode
opencode mcp add linear --url https://mcp.linear.app/mcp
# Gemini CLI
gemini mcp add --transport http linear https://mcp.linear.app/mcp
# Windsurf (Devin CLI)
devin mcp add linear https://mcp.linear.app/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "linear": {
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Notion</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http notion https://mcp.notion.com/mcp
# Codex
codex mcp add notion --url https://mcp.notion.com/mcp
# OpenCode
opencode mcp add notion --url https://mcp.notion.com/mcp
# Gemini CLI
gemini mcp add --transport http notion https://mcp.notion.com/mcp
# Windsurf (Devin CLI)
devin mcp add notion https://mcp.notion.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "notion": {
      "url": "https://mcp.notion.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Atlassian (Jira & Confluence)</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
# Codex
codex mcp add atlassian --url https://mcp.atlassian.com/v2/mcp
# OpenCode
opencode mcp add atlassian --url https://mcp.atlassian.com/v2/mcp
# Gemini CLI
gemini mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
# Windsurf (Devin CLI)
devin mcp add atlassian https://mcp.atlassian.com/v2/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "atlassian": {
      "url": "https://mcp.atlassian.com/v2/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Asana</b>: install</summary>

The older v1 `/sse` endpoint has been shut down; use v2.

```bash
# Claude Code
claude mcp add --transport http asana https://mcp.asana.com/v2/mcp
# Codex
codex mcp add asana --url https://mcp.asana.com/v2/mcp
# OpenCode
opencode mcp add asana --url https://mcp.asana.com/v2/mcp
# Gemini CLI
gemini mcp add --transport http asana https://mcp.asana.com/v2/mcp
# Windsurf (Devin CLI)
devin mcp add asana https://mcp.asana.com/v2/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "asana": {
      "url": "https://mcp.asana.com/v2/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Slack</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http slack https://mcp.slack.com/mcp
# Codex
codex mcp add slack --url https://mcp.slack.com/mcp
# OpenCode
opencode mcp add slack --url https://mcp.slack.com/mcp
# Gemini CLI
gemini mcp add --transport http slack https://mcp.slack.com/mcp
# Windsurf (Devin CLI)
devin mcp add slack https://mcp.slack.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "slack": {
      "url": "https://mcp.slack.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Todoist</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http todoist https://ai.todoist.net/mcp
# Codex
codex mcp add todoist --url https://ai.todoist.net/mcp
# OpenCode
opencode mcp add todoist --url https://ai.todoist.net/mcp
# Gemini CLI
gemini mcp add --transport http todoist https://ai.todoist.net/mcp
# Windsurf (Devin CLI)
devin mcp add todoist https://ai.todoist.net/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "todoist": {
      "url": "https://ai.todoist.net/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>ClickUp</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http clickup https://mcp.clickup.com/mcp
# Codex
codex mcp add clickup --url https://mcp.clickup.com/mcp
# OpenCode
opencode mcp add clickup --url https://mcp.clickup.com/mcp
# Gemini CLI
gemini mcp add --transport http clickup https://mcp.clickup.com/mcp
# Windsurf (Devin CLI)
devin mcp add clickup https://mcp.clickup.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "clickup": {
      "url": "https://mcp.clickup.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Intercom</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http intercom https://mcp.intercom.com/mcp
# Codex
codex mcp add intercom --url https://mcp.intercom.com/mcp
# OpenCode
opencode mcp add intercom --url https://mcp.intercom.com/mcp
# Gemini CLI
gemini mcp add --transport http intercom https://mcp.intercom.com/mcp
# Windsurf (Devin CLI)
devin mcp add intercom https://mcp.intercom.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "intercom": {
      "url": "https://mcp.intercom.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Resend</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http resend https://mcp.resend.com/mcp
# Codex
codex mcp add resend --url https://mcp.resend.com/mcp
# OpenCode
opencode mcp add resend --url https://mcp.resend.com/mcp
# Gemini CLI
gemini mcp add --transport http resend https://mcp.resend.com/mcp
# Windsurf (Devin CLI)
devin mcp add resend https://mcp.resend.com/mcp
# Alternative
claude mcp add resend -e RESEND_API_KEY=YOUR_KEY -- npx -y resend-mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "resend": {
      "url": "https://mcp.resend.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Airtable</b>: install</summary>

```bash
# Claude Code
claude mcp add airtable -e AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# Codex
codex mcp add airtable --env AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# OpenCode
opencode mcp add airtable --env AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY -- npx -y airtable-mcp-server
# Gemini CLI
gemini mcp add -e AIRTABLE_API_KEY=YOUR_AIRTABLE_API_KEY airtable npx -- -y airtable-mcp-server
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "airtable": {
      "command": "npx",
      "args": [
        "-y",
        "airtable-mcp-server"
      ],
      "env": {
        "AIRTABLE_API_KEY": "YOUR_AIRTABLE_API_KEY"
      }
    }
  }
}
```

</details>


### Cloud & infra

| Server | What it does | Maintained by | Transport · auth |
|---|---|---|---|
| [Cloudflare](https://github.com/cloudflare/mcp) | Reach the whole Cloudflare API with code execution through one server. | Official (Cloudflare) | Remote · OAuth |
| [Vercel](https://vercel.com/docs/mcp/vercel-mcp) | Projects, deployments and logs on Vercel. | Official (Vercel) | Remote · OAuth |
| [Netlify](https://github.com/netlify/netlify-mcp) | Create, deploy and manage Netlify sites. | Official (Netlify) | Local |
| [Terraform](https://github.com/hashicorp/terraform-mcp-server) | Registry lookups for providers and modules, plus workspace tools. | Official (HashiCorp) | Local |
| [Kubernetes](https://github.com/containers/kubernetes-mcp-server) | Inspect and operate Kubernetes and OpenShift clusters. | Community (containers org, Red Hat) | Local |

<details>
<summary><b>Cloudflare</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp
# Codex
codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp
# OpenCode
opencode mcp add cloudflare --url https://mcp.cloudflare.com/mcp
# Gemini CLI
gemini mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp
# Windsurf (Devin CLI)
devin mcp add cloudflare https://mcp.cloudflare.com/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "cloudflare": {
      "url": "https://mcp.cloudflare.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Vercel</b>: install</summary>

```bash
# Claude Code
claude mcp add --transport http vercel https://mcp.vercel.com
# Codex
codex mcp add vercel --url https://mcp.vercel.com
# OpenCode
opencode mcp add vercel --url https://mcp.vercel.com
# Gemini CLI
gemini mcp add --transport http vercel https://mcp.vercel.com
# Windsurf (Devin CLI)
devin mcp add vercel https://mcp.vercel.com
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "vercel": {
      "url": "https://mcp.vercel.com"
    }
  }
}
```

</details>

<details>
<summary><b>Netlify</b>: install</summary>

```bash
# Claude Code
claude mcp add netlify -- npx -y @netlify/mcp
# Codex
codex mcp add netlify -- npx -y @netlify/mcp
# OpenCode
opencode mcp add netlify -- npx -y @netlify/mcp
# Gemini CLI
gemini mcp add netlify npx -- -y @netlify/mcp
# Windsurf (Devin CLI)
devin mcp add netlify -- npx -y @netlify/mcp
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "netlify": {
      "command": "npx",
      "args": [
        "-y",
        "@netlify/mcp"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Terraform</b>: install</summary>

Requires Docker.

```bash
# Claude Code
claude mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# Codex
codex mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# OpenCode
opencode mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# Gemini CLI
gemini mcp add terraform docker -- run -i --rm hashicorp/terraform-mcp-server
# Windsurf (Devin CLI)
devin mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "hashicorp/terraform-mcp-server"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Kubernetes</b>: install</summary>

```bash
# Claude Code
claude mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# Codex
codex mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# OpenCode
opencode mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
# Gemini CLI
gemini mcp add kubernetes npx -- -y kubernetes-mcp-server@latest
# Windsurf (Devin CLI)
devin mcp add kubernetes -- npx -y kubernetes-mcp-server@latest
```

```jsonc
// Cursor: ~/.cursor/mcp.json  |  Windsurf: .devin/mcp_config.json  |  VS Code/Copilot: same shape plus "type" (see client setup)
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": [
        "-y",
        "kubernetes-mcp-server@latest"
      ]
    }
  }
}
```

</details>


## Security notes

- An MCP server can act with the permissions you give it. Read what a server does before you add it, and start with read-only or narrowly scoped tokens where the server offers them.
- Never commit tokens. Snippets here use `YOUR_...` placeholders; keep real values in your shell environment or in a user-level config outside the repo.
- Local (stdio) servers run code on your machine. Remote servers receive whatever your agent sends them.

## Contributing

New servers are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: it lists what we check before merging.

## License

[MIT](LICENSE). Server names and logos belong to their owners. This list is maintained by the team behind [Runelay](https://runelay.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome_agent_mcp&utm_content=cta_block).
