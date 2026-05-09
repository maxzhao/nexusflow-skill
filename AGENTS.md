# NexusFlow MCP Agent Instructions

Use these instructions when connected to the MCP server exposed by the NexusFlow desktop application.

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
- UE plugin on Fab: search for `NexusFlow - AI-Powered Blueprint Assistant for Unreal Engine`

## MCP server model

The NexusFlow desktop app exposes a Streamable HTTP MCP server. The connected MCP client may show any configured server name or prefix. Do not hardcode a prefix; use the actual tools exposed by the client.

Expected tool names include:

- `get_connection_status`
- `get_ue_context`
- `search_skills`
- `load_skill`
- `load_knowledge`
- `execute_action`
- `search_templates`
- `load_template`
- `search_nodes`
- `execute_command`
- `execute_python_code`

## First checks

Before any UE or Blueprint operation:

1. Call `get_connection_status`.
2. Continue only if it reports `connected: true`.
3. Call `get_ue_context` to understand the current Unreal Editor state, selected assets, open blueprints, and relevant context.
4. Follow live MCP tool schemas over examples in this file.

If the MCP server is unavailable, ask the user to open NexusFlow, enable MCP mode, and confirm the MCP endpoint configured in the MCP client.

If the UE connection is unavailable, ask the user to open Unreal Engine, enable the NexusFlow UE plugin, and reconnect from NexusFlow.

## Preferred NexusFlow Skill workflow

Use progressive disclosure:

1. `search_skills` - search for a relevant NexusFlow Skill module using the user's goal.
2. `load_skill` - load the selected module guide and available knowledge topics.
3. `load_knowledge` - only when the guide or task indicates a specific topic is needed.
4. `execute_action` - execute the function with arguments constructed from the loaded guide and knowledge.

Do not skip directly to `execute_action` unless the relevant module guide is already loaded in the current conversation. Do not call `load_skill` repeatedly for the same module or `load_knowledge` repeatedly for the same module/topic.

## Tool usage rules

### `execute_action`

Use this as the primary write/operation interface when a NexusFlow Skill supports the task.

Typical parameters:

```json
{
  "module": "blueprint_skill",
  "function": "patch_graph",
  "kwargs": "{\"key\": \"value\"}",
  "timeout": 30
}
```

`kwargs` is a JSON-encoded object string unless the live MCP schema says otherwise. Construct it carefully and validate complex arguments before calling the tool.

### `search_templates` and `load_template`

Use `search_templates` to find reusable Blueprint snippets or patterns. Then call `load_template` by template name to retrieve the full simplified JSON definition. Do not repeatedly load the same template in one conversation.

### `search_nodes`

Use `search_nodes` when valid Blueprint node names, engine functions, or special nodes are needed and the loaded skill guide does not already provide enough detail.

### `execute_command`

Use `execute_command` for supported editor or console commands when no higher-level skill action is available or when the task is explicitly a command-style operation.

Typical parameters:

```json
{
  "cmd": "save",
  "args": "{}",
  "timeout": 30
}
```

`args` is usually a JSON-encoded object string when present.

### `execute_python_code`

Treat `execute_python_code` as the last resort. Use it only after:

1. Searching for a suitable skill.
2. Checking whether `execute_command` can solve the task.
3. Explaining why direct Python is necessary.
4. Getting explicit user confirmation.

Never use Python to guess or explore APIs. If direct Python fails, stop and report the failure instead of chaining more bypass attempts.

## Modification safety

When the user asks to modify an existing Blueprint, asset, or graph:

- Prefer local patching, appending, or parameter adjustment.
- Preserve existing user work that was not mentioned.
- Do not delete and recreate assets unless the user explicitly approved that approach.
- If a local patch is impossible, explain why and ask for confirmation before a full rewrite.

After write operations, verify with the most relevant available method: `get_ue_context`, a read/inspect action from the loaded skill, compile/save commands when appropriate, or user-visible UE feedback.

## Error handling

- `USER_CANCELLED`: stop immediately. Do not retry or bypass.
- `connected:false`: ask the user to open UE, ensure the NexusFlow UE plugin is installed/enabled, and reconnect from NexusFlow.
- `IPC server is not connected to UE`: same as disconnected; do not continue with write actions.
- Skill search returns no useful result: tell the user the requested operation is not currently supported by available NexusFlow Skills.
- Skill action fails: review the returned error and parameters, retry at most once with corrected arguments, then report `STATUS: BLOCKED` with the tool called, arguments summary, and returned error.
- MCP server unavailable: ask the user to open NexusFlow, enable MCP mode, and confirm the MCP endpoint configured in the MCP client.
- NexusFlow app missing: direct the user to <http://github.com/maxzhao/NexusFlow/releases>.
- UE plugin missing: direct the user to Fab and search `NexusFlow - AI-Powered Blueprint Assistant for Unreal Engine`.
- Unknown setup issue: direct the user to <http://nexusflow-docs.pages.dev>.

## Reporting style

Be explicit about which MCP capability was used and what the tool returned. Do not claim that UE or a Blueprint changed unless the MCP result confirms success or a follow-up verification confirms it.
