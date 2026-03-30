# MCP Server Registry

A community-maintained, open catalog of **Model Context Protocol (MCP) servers** for use with [PixoCoder](https://pixocoder.com) and any MCP-compatible AI agent.

## What is this?

This registry provides structured JSON definitions for MCP servers that can be discovered, installed, and configured directly from the PixoCoder marketplace. Each definition describes a server's capabilities, installation method, configuration schema, and required environment variables.

## Using with PixoCoder

The PixoCoder desktop app reads this registry at startup to populate the **MCP Marketplace**. You can:

1. Browse available servers in the marketplace tab
2. Click **Install** on any server to add it to your agent
3. Configure required API keys and settings via the UI
4. The server is automatically wired into your PixoCoder AI agent session

PixoCoder fetches the latest index from:
```
https://raw.githubusercontent.com/nanohits/mcp-registry/main/index.json
```

## JSON Schema

Each server definition file is a JSON object with the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Unique kebab-case identifier (e.g. `github`, `brave-search`) |
| `name` | string | ✅ | Human-readable display name |
| `description` | string | ✅ | Short description of what the server does |
| `version` | string | ✅ | Current version string |
| `tags` | string[] | ✅ | Category tags (e.g. `["community", "database", "sql"]`) |
| `runtime` | string | ✅ | Runtime type: `node`, `python`, or `binary` |
| `author` | string | | Author or maintainer name |
| `homepage` | string | | URL to the server's homepage or source repo |
| `install` | object | ✅ | Installation configuration (see below) |
| `env` | object[] | | Required/optional environment variables |

### `install` object

```json
{
  "install": {
    "type": "npx",
    "package": "@modelcontextprotocol/server-github",
    "args": []
  }
}
```

| Field | Description |
|-------|-------------|
| `type` | One of: `npx`, `uvx`, `binary`, `docker` |
| `package` | The npm package, PyPI package, or Docker image name |
| `args` | Static arguments passed to the server process |

### `env` array

```json
{
  "env": [
    {
      "name": "GITHUB_TOKEN",
      "description": "GitHub personal access token with repo scope",
      "required": true
    }
  ]
}
```

### Example full definition

```json
{
  "id": "github",
  "name": "GitHub",
  "description": "Interact with GitHub repositories, issues, PRs, and more via the GitHub API.",
  "version": "1.0.0",
  "tags": ["community", "development", "version-control"],
  "runtime": "node",
  "author": "Anthropic",
  "homepage": "https://github.com/modelcontextprotocol/servers",
  "install": {
    "type": "npx",
    "package": "@modelcontextprotocol/server-github",
    "args": []
  },
  "env": [
    {
      "name": "GITHUB_TOKEN",
      "description": "GitHub personal access token",
      "required": true
    }
  ]
}
```

## Available Servers

| ID | Name | Tags | Runtime |
|----|------|------|---------|
| airtable | Airtable | community, data, spreadsheet | node |
| aws | AWS | community, cloud, aws | node |
| brave-search | Brave Search | community, search, web | node |
| discord | Discord | community, communication, messaging | node |
| docker | Docker | community, devops, containers | node |
| elasticsearch | Elasticsearch | community, database, search | node |
| email | Email | community, communication, email | node |
| everything | Everything | official, testing, demo | node |
| fetch | Fetch | official, web, utilities | node |
| figma | Figma | community, design, ui | node |
| filesystem | Filesystem | official, files, utilities | node |
| git | Git | official, version-control, development | node |
| github | GitHub | community, development, version-control | node |
| gitlab | GitLab | community, development, version-control | node |
| google-calendar | Google Calendar | community, productivity, calendar | node |
| google-drive | Google Drive | community, productivity, storage | node |
| google-maps | Google Maps | community, maps, location | node |
| huggingface | HuggingFace | community, ai, ml | node |
| jira | Jira | community, productivity, project-management | node |
| kubernetes | Kubernetes | community, devops, containers | node |
| linear | Linear | community, productivity, project-management | node |
| memory | Memory | official, memory, knowledge | node |
| mongodb | MongoDB | community, database, nosql | node |
| mysql | MySQL | community, database, sql | node |
| notion | Notion | community, productivity, notes | node |
| npm | npm | community, development, packages | node |
| openai | OpenAI | community, ai, llm | node |
| pdf | PDF | community, files, documents | node |
| playwright | Playwright | community, browser, automation | node |
| postgresql | PostgreSQL | community, database, sql | node |
| redis | Redis | community, database, cache | node |
| screenshot | Screenshot | community, utilities, browser | node |
| sentry | Sentry | community, monitoring, devops | node |
| sequential-thinking | Sequential Thinking | official, reasoning, thinking | node |
| shell | Shell | community, utilities, shell | node |
| slack | Slack | community, communication, messaging | node |
| sqlite | SQLite | community, database, sql | node |
| stripe | Stripe | community, payments, finance | node |
| supabase | Supabase | community, database, backend | node |
| telegram | Telegram | community, communication, messaging | node |
| time | Time | official, time, utilities | node |
| todoist | Todoist | community, productivity, tasks | node |
| vercel | Vercel | community, cloud, deployment | node |
| weather | Weather | community, weather, utilities | node |

## Contributing

We welcome new MCP server definitions! To add a server:

1. **Fork** this repository
2. **Create** a new JSON file in the root directory named `<server-id>.json`
3. Follow the schema documented above — all required fields must be present
4. **Test** that your JSON is valid (`python3 -m json.tool yourfile.json`)
5. **Submit a Pull Request** with a brief description of the server

### Guidelines

- Use a unique, descriptive `id` in kebab-case
- Keep `description` concise (under 120 characters)
- Always include a `homepage` linking to the source repository
- List environment variables with clear `description` text so users know what to provide
- Use appropriate `tags` from: `official`, `community`, `database`, `development`, `communication`, `productivity`, `devops`, `cloud`, `utilities`, `ai`, `web`, `monitoring`, `payments`, `files`, `browser`, `automation`

## License

MIT — see [LICENSE](LICENSE)

---

Built for [PixoCoder](https://pixocoder.com) · [Report an issue](https://github.com/nanohits/mcp-registry/issues)
