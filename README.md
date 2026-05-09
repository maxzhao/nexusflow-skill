# NexusFlow Skill

NexusFlow Skill is a portable instruction package for using the MCP server built into the NexusFlow desktop application.

It helps MCP-capable agents such as Cursor, Claude Code, and AGENTS-compatible coding tools operate Unreal Engine workflows through NexusFlow.

## What It Enables

When connected to NexusFlow MCP, an agent can:

- Check the NexusFlow to Unreal Engine connection status.
- Inspect the current Unreal Editor context.
- Discover and load NexusFlow Skill modules.
- Execute guided UE actions through `execute_action`.
- Search Blueprint nodes and engine functions.
- Search and load reusable Blueprint templates.
- Run supported editor commands.

## Requirements

Before using this skill, the user should have:

1. NexusFlow desktop application installed and running.
2. MCP mode enabled in NexusFlow.
3. The MCP client connected to the NexusFlow MCP endpoint.
4. Unreal Engine open with the NexusFlow UE plugin installed and connected when UE operations are requested.

Links:

- NexusFlow releases: <https://github.com/maxzhao/NexusFlow/releases>
- NexusFlow documentation: <https://nexusflow-docs.pages.dev>
- UE plugin on Fab: search `NexusFlow - AI-Powered Blueprint Assistant for Unreal Engine`

## Install with skills.sh

```bash
npx skills add maxzhao/nexusflow-skill
```

## Files

```text
nexusflow-skill/
├── SKILL.md
├── AGENTS.md
├── CLAUDE.md
├── .cursor/rules/nexusflow.mdc
└── references/mcp-tools.md
```

## Agent Entrypoints

- `SKILL.md`: universal skill entrypoint.
- `AGENTS.md`: canonical plain Markdown instructions for AGENTS-compatible tools.
- `CLAUDE.md`: Claude Code entrypoint.
- `.cursor/rules/nexusflow.mdc`: Cursor rule.
- `references/mcp-tools.md`: detailed MCP tool notes.

## Recommended Agent Workflow

```text
get_connection_status
  -> get_ue_context
  -> search_skills
  -> load_skill
  -> [load_knowledge]
  -> execute_action
```

Use live MCP tool schemas as the source of truth. Tool prefixes can vary by client configuration.

## License

MIT. This license applies to this instruction package only. NexusFlow desktop application and UE plugin are distributed separately under their own license terms.
