# OpenAI Agents + Archivist AI

Build AI agents that use the Archivist REST API for TTRPG campaign data retrieval using the OpenAI Agents SDK.

These examples use OpenAI function calling to query campaign data from the [Archivist AI API](https://developers.myarchivist.ai).

## Prerequisites

- Python 3.11+
- An [Archivist AI](https://www.myarchivist.ai) account with an API key
- An [OpenAI](https://platform.openai.com) API key

## Setup

```bash
cd examples/openai-agents
pip install -r requirements.txt
```

Set your environment variables:

```bash
export ARCHIVIST_API_KEY="your-archivist-api-key"
export OPENAI_API_KEY="your-openai-api-key"
```

Get your Archivist API key from the [Developer tab](https://app.myarchivist.ai/profile?section=dev) in your profile.

## Examples

### Session Recap Agent

Automatically generate session recaps by pulling session data, beats, moments, and character information.

```bash
python session_recap_agent.py
```

### NPC Recall Agent

Ask natural language questions about NPCs, their backstories, relationships, and appearances across sessions.

```bash
python npc_recall_agent.py
```

### GM Copilot

A game master assistant that combines Archivist campaign retrieval with OpenAI for prep, improvisation, and continuity.

```bash
python gm_copilot.py
```

### Read a Location Map Using Remote MCP

Use the Responses API to call the Archivist MCP server directly. This example exposes only the map read tool and asks for approval before sharing map data with OpenAI. Use an up-to-date OpenAI Python SDK, an MCP-capable model, and an Archivist OAuth access token with `agent_read` and campaign manager access. Set `OPENAI_MODEL`, `ARCHIVIST_MCP_ACCESS_TOKEN`, `ARCHIVIST_CAMPAIGN_ID`, and `ARCHIVIST_LOCATION_ID` in your environment.

```python
import os
from openai import OpenAI

client = OpenAI()
model = os.environ["OPENAI_MODEL"]
campaign_id = os.environ["ARCHIVIST_CAMPAIGN_ID"]
location_id = os.environ["ARCHIVIST_LOCATION_ID"]
tools = [{
    "type": "mcp",
    "server_label": "archivist",
    "server_url": "https://mcp.myarchivist.ai/mcp",
    "authorization": os.environ["ARCHIVIST_MCP_ACCESS_TOKEN"],
    "allowed_tools": ["get-location-map-tool"],
    "require_approval": "always",
}]

response = client.responses.create(
    model=model,
    tools=tools,
    input=(
        f"Find the map at location {location_id} in campaign {campaign_id}. "
        "Report its pixel dimensions. Ask me to choose if there are multiple maps."
    ),
)

while requests := [item for item in response.output if item.type == "mcp_approval_request"]:
    approvals = []
    for request in requests:
        answer = input(f"Allow {request.name} with {request.arguments}? [y/N] ")
        approvals.append({
            "type": "mcp_approval_response",
            "approval_request_id": request.id,
            "approve": answer.strip().lower() == "y",
        })
    response = client.responses.create(
        model=model,
        tools=tools,
        previous_response_id=response.id,
        input=approvals,
    )

print(response.output_text)
```

Pass the access token itself in `authorization`. The request above uses the exact name returned by MCP discovery. If several maps match, ask the user which map to use and supply its `map_id` on the next read. The underlying MCP result includes structured metadata and can include a fogged GM PNG as an image content item. [OpenAI remote MCP guide](https://developers.openai.com/api/docs/guides/tools-connectors-mcp), [Archivist map tool reference](../../docs/mcp-tool-reference.md#location-maps)

## How It Works

The standalone Python agents define Archivist REST API calls as OpenAI function tools. When the model decides it needs campaign data, it calls the appropriate function, which hits the Archivist REST API at `https://api.myarchivist.ai/v1/`. The results are fed back to the model for synthesis.

The remote MCP example uses tool discovery on the Archivist MCP server. Claude Desktop and Cursor can also connect to the same server. [MCP setup](../../README.md#connect-via-mcp-model-context-protocol)
