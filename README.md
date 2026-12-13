# Archivist AI Agent Examples

Build AI agents powered by your TTRPG campaign data. This repository contains working examples, configuration files, and reference documentation for integrating [Archivist AI](https://www.myarchivist.ai) with AI assistants and agent frameworks.

Archivist AI is a **TTRPG campaign memory platform** for game masters and players. It turns Discord sessions, uploaded audio, transcripts, and play-by-post content into structured campaign history -- characters, locations, factions, items, quests, session timelines, and more -- that can be searched, queried, and used by AI agents.

## Quick Start

### Connect via MCP (Model Context Protocol)

The Archivist MCP server gives AI assistants direct access to your campaign data — read and write. OAuth clients use PKCE; programmatic clients can pass an API key as a Bearer token. Write tools require the `agent_write` OAuth scope.

**MCP Server URL:** `https://mcp.myarchivist.ai/mcp`
**Transport:** Streamable HTTP
**Authentication:** OAuth 2.0 (authorization code + PKCE) or Bearer token

### Claude.ai (Connectors Directory)

Connect Archivist as a remote MCP connector in Claude on the web — no config file required.

1. Open **Settings → Connectors** in [claude.ai](https://claude.ai)
2. Add custom connector URL: `https://mcp.myarchivist.ai/mcp`
3. Complete OAuth sign-in with your Archivist account

Full guide: [examples/claude-ai/README.md](examples/claude-ai/README.md)

### Claude Desktop

Add `https://mcp.myarchivist.ai/mcp` under **Customize → Connectors** and sign in to Archivist. [Claude Desktop setup](examples/claude-desktop/)

### Cursor

Add to your `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "archivist-ai": {
      "type": "streamable-http",
      "url": "https://mcp.myarchivist.ai/mcp"
    }
  }
}
```

### Windsurf

Add to your MCP configuration:

```json
{
  "mcpServers": {
    "archivist-ai": {
      "serverUrl": "https://mcp.myarchivist.ai/mcp"
    }
  }
}
```

## Examples

| Example | Description | Language |
|---------|-------------|----------|
| [Claude.ai Setup](examples/claude-ai/) | Connect Archivist to Claude on the web via OAuth connector | Config |
| [Claude Desktop Setup](examples/claude-desktop/) | Connect Archivist to Claude Desktop via MCP | Config |
| [Cursor Setup](examples/cursor/) | Connect Archivist to Cursor IDE via MCP | Config |
| [Windsurf Setup](examples/windsurf/) | Connect Archivist to Windsurf IDE via MCP | Config |
| [Session Recap Agent](examples/openai-agents/session_recap_agent.py) | Generate session recaps automatically | Python |
| [NPC Recall Agent](examples/openai-agents/npc_recall_agent.py) | Ask questions about campaign lore and NPCs | Python |
| [GM Copilot](examples/openai-agents/gm_copilot.py) | GM assistant with function calling + Archivist retrieval | Python |
| [Read a location map with OpenAI](examples/openai-agents/README.md#read-a-location-map-using-remote-mcp) | Request map metadata with the Responses API and approve the MCP read | Python |
| [Session Recap (TypeScript)](examples/typescript-agents/session-recap.ts) | Generate session recaps with AI SDK | TypeScript |
| [Campaign Explorer](examples/typescript-agents/campaign-explorer.ts) | Interactive campaign Q&A agent | TypeScript |

## MCP Tools Reference

The Archivist MCP server exposes read and write tools. Use `tools/list` on your connection to discover the tools available to that client. Read tools are idempotent. Delete tools are destructive and idempotent.

For the complete parameter reference, see [docs/mcp-tool-reference.md](docs/mcp-tool-reference.md). Source of truth: [mcp.myarchivist.ai README](https://github.com/Astrotomic/mcp.myarchivist.ai).

**Before editing text fields:** pass `with_links: true` on get/list calls for characters, factions, locations, items, beats, moments, sessions, and journals so `[[wikilink]]` markup is preserved on round-trip writes.

### Read Tools

### Campaigns (read)

| Tool | Description |
|------|-------------|
| `list_campaigns` | List your campaigns. Returns a paginated list. |
| `get_campaign` | Get a specific campaign by ID. |
| `get_campaign_stats` | Get statistics for a campaign: character count, session count, and more. |

### Characters (read)

| Tool | Description |
|------|-------------|
| `list_characters` | List characters in a campaign. Filter by name, type (PC/NPC/Creature), or approval status. |
| `get_character` | Get a character by ID including aliases, backstory, and `player_name`. Pass `with_properties: true` for its Properties tables. |
| `get_character_arc` | A PC's Character Arc by theme. `status`: `approved`, `pending` (awaiting review, with `run_id`) or `all`. |

Creatures use the Character tools with `type: "Creature"`; pass `character_type: "Creature"` to `list_characters` to filter results, including alongside `search`. Links and images use the canonical `Character` entity type and record ID.

### Sessions (read)

| Tool | Description |
|------|-------------|
| `list_sessions` | List game sessions in a campaign. Filter by session type or public-only. |
| `get_session` | Get a session by ID. Optionally include related beats and moments. |
| `get_session_cast_analysis` | Get cast analysis for a session: talk-share breakdown and core metrics. |
| `get_session_handout` | Get the generated session handout: summary, outlines, and spotlights. |
| `get_session_transcript` | Get the cleaned session transcript with utterances and aggregate stats. |

### Story Structure (read)

| Tool | Description |
|------|-------------|
| `list_beats` | List beats in a campaign, ordered by index. Beats represent story moments (major, minor, step). |
| `get_beat` | Get a specific beat by ID. |
| `list_moments` | List moments in a campaign or session. Moments capture memorable quotes and events. |
| `get_moment` | Get a specific moment by ID. |

### World Building (read)

| Tool | Description |
|------|-------------|
| `list_factions` | List factions in a campaign. Factions represent guilds, organisations, or other groups. |
| `get_faction` | Get a specific faction by ID. Accepts `with_properties`. |
| `list_locations` | List locations in a campaign. Locations can be nested (cities, taverns, dungeons, etc.). |
| `get_location` | Get a specific location by ID. Accepts `with_properties`. |
| `get-location-map-tool` | Get a location map's metadata, authenticated image path, and an optional PNG preview. Requires campaign manager access. |
| `list_items` | List items in a campaign. Items include weapons, armour, artefacts, and other notable objects. |
| `get_item` | Get a specific item by ID. Accepts `with_properties`. |

### Quests (read)

| Tool | Description |
|------|-------------|
| `list_quests` | List quests with pagination. Filter by status or category. |
| `get_quest` | Get a fully expanded quest: objectives, progress log, related entities, and session provenance. |

### Journals (read)

| Tool | Description |
|------|-------------|
| `list_journals` | List journal entries in a campaign. Content omitted from list; use get_journal for full content. |
| `get_journal` | Get a journal entry by ID including full content and permission level. |
| `list_journal_folders` | List journal folders for a campaign, ordered by path and position for tree rendering. |
| `get_journal_folder` | Get a specific journal folder by ID. |

### Relationships (read)

| Tool | Description |
|------|-------------|
| `list_links` | List links between entities. Filter by source/target entity and relationship alias. |

### Write Tools

Write tools mirror the REST API. Campaign delete, session create/delete, beat reorder/batch-edit, campaign settings, cast/member management, and multipart recording uploads are **not** exposed.

| Category | Tools |
|----------|-------|
| Campaigns | `create_campaign`, `update_campaign` |
| Sessions | `patch_session`, `update_session` |
| Beats | `create_beat`, `update_beat`, `delete_beat` |
| Moments | `create_moment`, `update_moment`, `delete_moment` |
| Characters | `create_character`, `update_character`, `delete_character` |
| Character Arc | `create_character_arc_facet`, `update_character_arc_facet`, `delete_character_arc_facet`, `review_character_arc_run` |
| Properties | `update_entity_properties` (characters, factions, locations, items) |
| Factions | `create_faction`, `update_faction`, `delete_faction` |
| Locations | `create_location`, `update_location`, `delete_location` |
| Maps | `update-map-tool`, `delete-map-tool` |
| Items | `create_item`, `update_item`, `delete_item` |
| Quests | `create_quest`, `update_quest`, `delete_quest` |
| Journals | `create_journal`, `update_journal`, `delete_journal` |
| Journal folders | `create_journal_folder`, `update_journal_folder`, `delete_journal_folder` |
| Links | `create_link`, `update_link`, `delete_link`, `bulk_link_maintenance` |

### Image Tools

| Tool | Description |
|------|-------------|
| `get_image_usage` | Check image quota for a campaign. |
| `init_image_upload` | Step 1: reserve object key and presigned PUT URL. |
| `complete_image_upload` | Step 2: validate upload, moderate, and optionally attach. |
| `delete_entity_image` | Detach/delete by entity or by managed image URL. |

See [location maps](docs/mcp-tool-reference.md#location-maps) for map tool parameters, revision checks, and the REST map upload flow.

Direct upload requires an HTTP PUT to the presigned URL between init and complete — outside the MCP transport. Clients that cannot make arbitrary PUTs need a human (or a separate service) to perform that step.

There is no AI image-generation MCP tool. Generation stays in the Archivist AI app and on the REST API (`POST /v1/images/generate`).

## REST API

For direct API access without MCP, use the Archivist REST API:

- **Base URL:** `https://api.myarchivist.ai`
- **Authentication:** `x-api-key` header
- **OpenAPI Spec:** `https://api.myarchivist.ai/openapi.json`
- **Developer Portal:** [developers.myarchivist.ai](https://developers.myarchivist.ai)
- **API Playground:** [developers.myarchivist.ai/playground](https://developers.myarchivist.ai/playground)

Get your API key from the [Developer tab](https://app.myarchivist.ai/profile?section=dev) in your Archivist profile.

## Available On

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Astrotomic/archivist-ai) — `io.github.Astrotomic/archivist-ai`
- [Smithery](https://smithery.ai/servers/me-26lt/archivist-ai)
- [Glama](https://glama.ai/mcp/connectors/ai.myarchivist.mcp/mcp-archivist-ai)
- [mcp.so](https://mcp.so/server/archivist-ai/Archivist%20AI)

## Connectors Directory (Anthropic)

Preparing for Claude's Connectors Directory? Start here:

- [Anthropic submission guide](docs/anthropic-connectors-directory.md)
- [Claude.ai setup](examples/claude-ai/README.md)
- [Reviewer guide template](docs/reviewer-guide.md)
- [Tool testing matrix](docs/tool-testing.md)
- [Tools manifest for submission form](docs/tools-directory-manifest.md)

Verify live server metadata:

```bash
./scripts/verify-server-card.sh
```

## Resources

- [Archivist AI](https://www.myarchivist.ai) -- Product homepage
- [Developer Portal](https://developers.myarchivist.ai) -- API docs, playground, guides
- [MCP Server Card](https://mcp.myarchivist.ai/.well-known/mcp/server-card.json) -- Machine-readable server capabilities
- [For AI Agents](docs/for-ai-agents.md) -- Structured guide for LLM tool selection
- [MCP Tool Reference](docs/mcp-tool-reference.md) -- Complete tool documentation
- [Anthropic Connectors Directory](docs/anthropic-connectors-directory.md) -- Submission checklist
- [Privacy Policy](https://www.myarchivist.ai/privacy) -- Required for directory submission
- [Discord](https://discord.gg/t3yk6AWyg7) -- Community and support

## License

MIT
