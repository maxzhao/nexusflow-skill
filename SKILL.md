---
name: nexusflow-skill
description: Operate Unreal Engine and Blueprint workflows through the NexusFlow desktop application's MCP server.
---

# NexusFlow MCP Skill

Use this skill when connected to the MCP server exposed by the NexusFlow desktop application.

NexusFlow provides MCP tools for inspecting Unreal Engine context, discovering NexusFlow Skills, executing guided UE actions, searching Blueprint nodes, using Blueprint templates, and running supported editor commands.

Use the connected MCP client's live tool list and schemas as the source of truth. The MCP server name and tool prefix can vary by client configuration.

## Expected setup

Before using NexusFlow MCP tools, the user should have:

- NexusFlow desktop application installed and running.
- MCP mode enabled in NexusFlow.
- The MCP client connected to the NexusFlow MCP endpoint.
- Unreal Engine open with the NexusFlow UE plugin installed and connected when UE operations are requested.

If setup is missing, guide the user to:

- NexusFlow desktop app releases: <http://github.com/maxzhao/NexusFlow/releases>
- NexusFlow documentation: <http://nexusflow-docs.pages.dev>
- UE plugin on Fab: search `NexusFlow - AI-Powered Blueprint Assistant for Unreal Engine`

## First checks

Before any UE or Blueprint operation:

1. Call `get_connection_status`.
2. Continue only if it reports `connected: true`.
3. Call `get_ue_context` to inspect the current Unreal Editor context.
4. Follow the live MCP tool schemas shown by the client.

If the MCP server is unavailable, ask the user to open NexusFlow, enable MCP mode, and confirm the MCP endpoint configured in the MCP client.

If the UE connection is unavailable, ask the user to open Unreal Engine, enable the NexusFlow UE plugin, and reconnect from NexusFlow.

## Preferred workflow

Use NexusFlow's progressive disclosure workflow:

1. `search_skills` - search for a relevant NexusFlow Skill module.
2. `load_skill` - load the selected module guide and available knowledge topics.
3. `load_knowledge` - load a specific topic only when needed.
4. `execute_action` - execute the function with arguments derived from the loaded guide and knowledge.

Do not repeatedly load the same skill module, knowledge topic, or template in one conversation.

## MCP tool guide

See `references/mcp-tools.md` for detailed tool usage.

Core tools:

- `get_connection_status`: check whether NexusFlow is connected to Unreal Engine.
- `get_ue_context`: inspect the current Unreal Editor state.
- `search_skills`, `load_skill`, `load_knowledge`, `execute_action`: discover and execute NexusFlow Skill functions.
- `search_templates`, `load_template`: discover reusable Blueprint templates.
- `search_nodes`: search Blueprint nodes and engine functions.
- `execute_command`: run supported editor or console commands.
- `execute_python_code`: run direct Python only as a confirmed last resort.

## Safety rules

- Prefer local, incremental modifications to existing assets.
- Preserve existing Blueprint, graph, and asset content unless the user explicitly asks to replace it.
- Ask for confirmation before full rewrites or destructive changes.
- Verify write operations through MCP results, UE context, compile/save commands, or a relevant inspect action.
- Stop immediately on `USER_CANCELLED`.
- Retry a failed skill action at most once with corrected parameters, then report `STATUS: BLOCKED` with the relevant tool, argument summary, and returned error.

## Portable entrypoints

Equivalent portable entrypoints are included for common clients:

- `AGENTS.md` for agents that read AGENTS instructions.
- `CLAUDE.md` for Claude Code.
- `.cursor/rules/nexusflow.mdc` for Cursor.
