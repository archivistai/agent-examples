# Claude Desktop + Archivist AI MCP

Connect your TTRPG campaign data to Claude Desktop using the Archivist AI MCP server.

## Setup

1. In Claude Desktop, go to **Customize → Connectors**.
2. Add a custom web connector with the URL `https://mcp.myarchivist.ai/mcp`.
3. Connect with OAuth and sign in to Archivist.
4. Enable the connector in a chat.

The remote connector is managed through your Claude account. [Anthropic remote connector setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## What You Can Do

Once connected, try prompts like:

- "List my campaigns and tell me about them"
- "Who are the major NPCs in my campaign?"
- "Summarize what happened in the last three sessions"
- "What quests are currently in progress?"
- "Tell me about the faction called the Thieves' Guild"
- "What items has the party collected?"
- "Find moments where a character named Kael was mentioned"
- "Find the saved map for the Sunken Observatory and tell me its dimensions."

## Available Tools

Your connection's scopes determine which tools Claude can use. Location map reads require campaign manager access and the `agent_read` OAuth scope. [MCP tool reference](../../docs/mcp-tool-reference.md)
