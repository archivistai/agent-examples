# Archivist AI MCP Tool Reference

Reference for tools on the Archivist AI MCP server.

**Server URL:** `https://mcp.myarchivist.ai/mcp`
**Transport:** Streamable HTTP
**Authentication:** OAuth 2.0 (PKCE) or Bearer token
**Server Card:** `https://mcp.myarchivist.ai/.well-known/mcp/server-card.json`

Use `tools/list` to discover tools available to your connection and take the names for programmatic calls from that response. Read tools are idempotent. Delete tools are destructive and idempotent. OAuth write tools require the `agent_write` scope.

**Wikilinks:** Before editing description, summary, moment content, or journal body fields, read with `with_links: true` on the matching get/list tool. See the [server README](https://github.com/Astrotomic/mcp.myarchivist.ai#wikilinks) for per-entity write contracts.

**Timeouts:** if a write tool reports that the API did not respond in time, the change may still have been saved. Read the record back before retrying.

**Not exposed:** campaign delete, session create/delete, beat reorder/batch-edit, campaign settings, cast/member management, multipart recording uploads, and first-party product-only API routes.

---

## Read Tools

### `list_campaigns`

List your MyArchivist campaigns. Returns a paginated list of campaigns.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `page` | integer | No | Page number (default: 1) |
| `size` | integer | No | Page size (default: 20) |

### `get_campaign`

Get a specific MyArchivist campaign by its ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |

### `get_campaign_stats`

Get statistics for a specific campaign: character count, session count, and more.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |

---

## Characters

### `list_characters`

List characters in a campaign. Optionally filter by name search, character type, and approval status. Creatures are Character records (`type: "Creature"`), so the same get/create/update/delete tools apply. Pass `character_type: "Creature"` to list only Creatures, including when searching by name.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID to list characters from |
| `search` | string | No | Search characters by name |
| `character_type` | string | No | Filter by type, e.g. PC, NPC, or Creature |
| `approved_only` | boolean | No | When true, only return approved characters (default: true) |

### `get_character`

Get a specific character by ID including aliases, backstory, and `player_name` (the assigned player's display name).

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `character_id` | string | Yes | The character ID |
| `with_properties` | boolean | No | Also return the entity's structured Properties tables (fields with key, field_type, options, connection_types, value, and `connections` with entity ids) |

---

## Character Arc

Character Arc is available for player characters (type `PC`): facets grouped under seven themes (`CharacterDevelopment`, `Relationships`, `CombatCapability`, `KnowledgeDiscovery`, `ReputationAffiliation`, `ItemsResources`, `ConditionsConsequences`), each tagged with a session.

### `get_character_arc`

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `character_id` | string | Yes | The PC's character ID |
| `status` | string | No | `approved` (canonical arc), `pending` (changes from session processing awaiting review, each with `run_id` and `previous_description` for updates), or `all` (default) |
| `session_id` | string | No | Only facets tagged with this session |

Facets with `hidden: true` are internal pipeline markers; ignore them.

---

## Sessions

### `list_sessions`

List game sessions in a campaign. Optionally filter by session type or public-only.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID to list sessions from |
| `session_type` | string | No | Filter by session type: audioUpload, playByPost, discordVoice |
| `public_only` | boolean | No | When true, only return publicly visible sessions |

### `get_session`

Get a specific game session by ID. Optionally include related beats and moments.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `session_id` | string | Yes | The session ID |
| `include_beats` | boolean | No | Include beats associated with this session |
| `include_moments` | boolean | No | Include moments associated with this session |

### `get_session_cast_analysis`

Get the cast analysis for a game session, including talk-share breakdown and core session metrics.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `session_id` | string | Yes | The session ID |

### `get_session_handout`

Get the generated session handout for a game session, including summary, outlines, spotlights, and notable moments.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `session_id` | string | Yes | The session ID |

### `get_session_transcript`

Get the cleaned transcript for a game session, including utterances, full text, and aggregate stats.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `session_id` | string | Yes | The session ID |

---

## Beats

### `list_beats`

List beats in a campaign, ordered by index. Beats represent story moments (major, minor, step).

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `session_id` | string | No | Filter beats by session |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_beat`

Get a specific beat by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `beat_id` | string | Yes | The beat ID |

---

## Moments

### `list_moments`

List moments in a campaign or session. Moments capture memorable quotes and events.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `session_id` | string | No | Filter moments by session |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_moment`

Get a specific moment by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `moment_id` | string | Yes | The moment ID |

---

## Factions

### `list_factions`

List factions in a campaign. Factions represent guilds, organisations, or other groups.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_faction`

Get a specific faction by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `faction_id` | string | Yes | The faction ID |
| `with_properties` | boolean | No | Also return the entity's structured Properties tables (fields with key, field_type, options, connection_types, value, and `connections` with entity ids) |

---

## Locations

### `list_locations`

List locations in a campaign. Locations can be nested (cities, taverns, dungeons, etc.).

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_location`

Get a specific location by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `location_id` | string | Yes | The location ID |
| `with_properties` | boolean | No | Also return the entity's structured Properties tables (fields with key, field_type, options, connection_types, value, and `connections` with entity ids) |

---

## Location Maps

Use these exact MCP tool names in raw calls and provider allowlists. Map tools require campaign manager access. OAuth connections need `agent_read` for reads and both `agent_read` and `agent_write` for writes.

### `get-location-map-tool`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `campaign_id` | string | Yes | Campaign containing the location |
| `location_id` | string | Yes | Location ID from the campaign |
| `map_id` | string | If several maps match | Specific map at that location |

If more than one map matches, use the returned names and IDs to choose a map, then retry with its ID. The result includes a map revision, dimensions when available, calibration metadata, and an authenticated `image_path` on `https://api.myarchivist.ai`. When available, the tool attaches a PNG with a maximum side of 512 pixels to the result's image content. It uses the GM perspective with fog applied. Treat the output as campaign data and confirm the audience before sharing it. If `preview_error` is present, the metadata is still usable. Refresh the read if the map changed during rendering.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get-location-map-tool",
    "arguments": {
      "campaign_id": "your_campaign_id",
      "location_id": "your_location_id"
    }
  }
}
```

### `update-map-tool`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `map_id` | string | Yes | Existing map ID |
| `expected_revision` | integer | Yes | Revision from a fresh map read |
| `name` | string | At least one editable field | New name |
| `scale` | string | At least one editable field | `world`, `region`, `settlement`, `district`, `site`, `interior`, or `encounter` |
| `image_url` | string | At least one editable field | HTTPS image URL returned by the Archivist map upload flow after the bytes have been uploaded |

To replace an image, start the map upload over REST at `POST /v1/maps/upload`, PUT its bytes to the returned presigned URL with the supplied headers, and pass the returned `image_url` to this tool. On a revision conflict, reread the map and review the intervening change before retrying. After a timeout, read the map back before retrying.

### `delete-map-tool`

Pass the exact `map_id`. This deletes the map, versions, and overlays and unlinks any child maps. The location record remains. Ask for confirmation with the map name and ID before using this destructive tool.

## Items

### `list_items`

List items in a campaign. Items include weapons, armour, artefacts, and other notable objects.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_item`

Get a specific item by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `item_id` | string | Yes | The item ID |
| `with_properties` | boolean | No | Also return the entity's structured Properties tables (fields with key, field_type, options, connection_types, value, and `connections` with entity ids) |

---

## Quests

### `list_quests`

List quests in a campaign with pagination. Filter by status (planned, in-progress, blocked, failed, done, n/a) or category (main, side, faction, personal, n/a).

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `status` | string | No | Filter by status: planned, in-progress, blocked, failed, done, n/a |
| `category` | string | No | Filter by category: main, side, faction, personal, n/a |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_quest`

Get a fully expanded quest by ID, including objectives, progress log, related entity refs, and session provenance.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `quest_id` | string | Yes | The quest ID |

---

## Journals

### `list_journals`

List journal entries in a campaign. Results are filtered to entries the caller can see. Content is omitted from the list; use `get_journal` to fetch full content.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `page` | integer | No | Page number |
| `size` | integer | No | Page size |

### `get_journal`

Get a specific journal entry by ID including full content and the caller's effective permission level.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `journal_id` | string | Yes | The journal entry ID |

### `list_journal_folders`

List journal folders for a campaign. Folders are ordered by path and position for tree rendering.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |

### `get_journal_folder`

Get a specific journal folder by ID.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `folder_id` | string | Yes | The journal folder ID |

---

## Links

### `list_links`

List links between entities in a campaign. Supports filtering by source/target entity and relationship alias.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | The campaign ID |
| `from_id` | string | No | Filter by source entity ID |
| `from_type` | string | No | Filter by source entity type: Character, Faction, Location, Item, Beat, Moment |
| `to_id` | string | No | Filter by target entity ID |
| `to_type` | string | No | Filter by target entity type |
| `alias` | string | No | Filter by relationship alias |

---

## Write Tools

Write tools mirror the REST API. Parameters match the corresponding `POST`, `PATCH`, `PUT`, or `DELETE` routes documented at [developers.myarchivist.ai/api-reference](https://developers.myarchivist.ai/api-reference). Below are the tool names grouped by domain; see the [server README](https://github.com/Astrotomic/mcp.myarchivist.ai#available-tools) for behavioral notes.

### Campaigns

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_campaign` | `title` | Subject to subscription campaign limit |
| `update_campaign` | `campaign_id` | Partial update (title, description, tones, flags) |

### Sessions

| Tool | Required params | Notes |
|------|-----------------|-------|
| `patch_session` | `session_id` | Partial update; explicit-link wikilink contract |
| `update_session` | `session_id` | Full PUT; explicit-link wikilink contract |

### Story structure

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_beat` | `campaign_id`, `label` | Explicit-link wikilink contract |
| `update_beat` | `beat_id` | |
| `delete_beat` | `beat_id` | Child beats have `parent_id` cleared |
| `create_moment` | `campaign_id`, `session_id` | Explicit-link wikilink contract |
| `update_moment` | `moment_id` | |
| `delete_moment` | `moment_id` | |

### Compendium

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_character` | `campaign_id`, `character_name` | Description/backstory auto-resolve wikilinks |
| `update_character` | `character_id` | Read with `with_links: true` before editing text |
| `delete_character` | `character_id` | Inbound wikilinks unbracketed automatically |
| `create_faction` | `campaign_id`, `name` | |
| `update_faction` | `faction_id` | |
| `delete_faction` | `faction_id` | |
| `create_location` | `campaign_id`, `name` | |
| `update_location` | `location_id` | Child locations cleared on delete |
| `delete_location` | `location_id` | |
| `create_item` | `campaign_id`, `name` | |
| `update_item` | `item_id` | |
| `delete_item` | `item_id` | |
| `update_entity_properties` | `campaign_id`, `entity_type`, `entity_id`, `properties` | Partial: only the keys sent change. Connection fields take entity ids/names (replace) or `{"add": [...], "remove": [...]}`; unknown keys or unresolved entities are rejected |

### Character Arc

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_character_arc_facet` | `character_id`, `theme`, `title`, `description` | Optional `session_id`; 409 if a current facet with that title exists in the theme |
| `update_character_arc_facet` | `character_id`, `facet_id` | Title/description changes create a new version (new id); theme/session-only changes retag in place |
| `delete_character_arc_facet` | `character_id`, `facet_id` | Restores the version it replaced (`restored_id`) |
| `review_character_arc_run` | `character_id`, `run_id`, `action` | `approve` or `decline` every pending change from one session-processing run |

### Quests

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_quest` | `campaign_id`, `quest_name` | No wikilinks; use `related_*` lists |
| `update_quest` | `quest_id` | Sent lists replace stored lists. Send objectives as `{id, text, status}` and `progress_log` entries as `{id, text, session_id?}` to keep each entry's id and session |
| `delete_quest` | `quest_id` | Deletes objectives and related refs |

### Journals

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_journal` | `campaign_id`, `title` | Returns `{success, id}` |
| `update_journal` | `entry_id` | PUT semantics |
| `delete_journal` | `entry_id` | |
| `create_journal_folder` | `campaign_id`, `name`, `path` | Owners/admins only |
| `update_journal_folder` | `folder_id` | |
| `delete_journal_folder` | `folder_id` | Entries move to campaign root |

### Links

| Tool | Required params | Notes |
|------|-----------------|-------|
| `create_link` | `campaign_id`, `from_id`, `from_type`, `to_id`, `to_type`, `alias` | Upserts on alias collision |
| `update_link` | `campaign_id`, `link_id`, `alias` | |
| `delete_link` | `campaign_id`, `link_id` | Does not rewrite source text |
| `bulk_link_maintenance` | `operation`, `campaign_id`, `target_id`, `target_type` | `add` \| `remove` \| `update`; returns `{success, task_id}` |

---

## Image Tools

Entity images can be attached to campaigns, characters, factions, locations, items, moments, and sessions. Upload only — AI image generation is not exposed as an MCP tool.

### `get_image_usage`

Return the account's image quota for a campaign.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | Campaign ID |

### `init_image_upload`

Step 1 of direct upload: reserve an object key and presigned PUT URL.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | Campaign ID |
| `entity_type` | string | Yes | `campaign`, `character`, `faction`, `location`, `item`, `moment`, `session`, or `gamesession` |
| `entity_id` | string | Yes | Target entity ID |
| `file_name` | string | Yes | Original filename |
| `content_type` | string | Yes | Must be `image/*` |

**Returns:** `object_key`, `upload_url`, `public_url`, `expires_in_seconds`. Client must HTTP PUT bytes to `upload_url` before step 2.

### `complete_image_upload`

Step 2: validate upload, run moderation, optionally attach.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | Campaign ID |
| `object_key` | string | Yes | From `init_image_upload` |
| `entity_type` | string | Yes | Same as init |
| `entity_id` | string | Yes | Same as init |
| `attach` | boolean | No | Attach to entity (default true) |

### `delete_entity_image`

Remove an image by entity or by managed URL.

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaign_id` | string | Yes | Campaign ID |
| `entity_type` | string | Conditional | With `entity_id` — detaches and deletes object |
| `entity_id` | string | Conditional | With `entity_type` |
| `image_url` | string | Conditional | Deletes object only (alternative to entity pair) |
