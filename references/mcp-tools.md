# NexusFlow MCP Tool Notes

Use live MCP tool schemas as the source of truth. The notes below describe the intended workflow and safety expectations.

## Connection tools

### `get_connection_status`

Call first before any UE operation. Continue only when the returned status indicates `connected: true`.

If not connected, ask the user to open NexusFlow, enable MCP mode, open Unreal Engine, ensure the NexusFlow UE plugin is enabled, and reconnect.

### `get_ue_context`

Call after a successful connection check. Use it to understand the current Unreal Editor state, selected assets, open blueprints, active graph, and other context returned by NexusFlow.

## NexusFlow Skill tools

Use this sequence for most UE and Blueprint tasks:

```text
search_skills -> load_skill -> [load_knowledge] -> execute_action
```

### `search_skills`

Search with a short natural-language query based on the user's goal. Choose the most relevant module from the returned results.

### `load_skill`

Load the selected module guide. The guide describes available functions, constraints, argument examples, and knowledge topics.

Load each module at most once per conversation unless the user explicitly resets context.

### `load_knowledge`

Load a topic only when the guide indicates it is needed or the task requires additional domain details. Load each module/topic pair at most once per conversation.

### `execute_action`

Execute the function described by the loaded guide.

Current schema uses:

```json
{
  "module": "module_name",
  "function": "function_name",
  "kwargs": "{}",
  "timeout": 30
}
```

`kwargs` is a JSON-encoded object string unless the live schema says otherwise.

## Blueprint helper tools

### `search_templates`

Search reusable Blueprint snippet templates when a user asks for a common behavior or pattern.

### `load_template`

Load the full template definition after `search_templates`. Do not repeatedly load the same template.

### `search_nodes`

Search Blueprint nodes and engine functions when the loaded guide does not provide enough node detail.

## Command and Python tools

### `execute_command`

Use for supported editor or console commands when no higher-level NexusFlow Skill action fits the task.

Current schema commonly uses:

```json
{
  "cmd": "command_name",
  "args": "{}",
  "timeout": 30
}
```

`args` is an optional JSON-encoded object string unless the live schema says otherwise.

### `execute_python_code`

Use only as a confirmed last resort:

1. Search for a suitable NexusFlow Skill.
2. Check whether `execute_command` can solve the task.
3. Explain why Python is necessary.
4. Get explicit user confirmation.

Do not use Python for API guessing or exploratory probing. If Python fails, stop and report the result.

## Result handling

- Treat MCP tool output as authoritative.
- Do not claim success until an action returns success or follow-up verification confirms the change.
- On business errors, inspect the error code/message and correct arguments at most once.
- On `USER_CANCELLED`, stop immediately.
