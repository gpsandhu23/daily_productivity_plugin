# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~email` might mean Gmail, Microsoft 365, or any other email provider with an MCP server.

Plugins are **tool-agnostic** — they describe workflows in terms of categories (email, chat, calendar, etc.) rather than specific products. The `.mcp.json` pre-configures specific MCP servers, but any MCP server in that category works.

## Connectors for this plugin

| Category | Placeholder | Included servers | Other options |
|----------|-------------|-----------------|---------------|
| Email | `~~email` | Gmail | Microsoft 365 |
| Chat | `~~chat` | Slack | Microsoft Teams |
| Calendar | `~~calendar` | Google Calendar | Microsoft 365 |
| Issue tracker | `~~issue tracker` | Linear, Atlassian (Jira/Confluence) | Asana, Monday, ClickUp |

## Cross-plugin relationship

This plugin reads `TASKS.md` from the **productivity** plugin to provide context in morning briefings, end-of-day reviews, and action item tracking. It **never creates or modifies** `TASKS.md` without explicit user confirmation — the productivity plugin owns that file.

When offering to add discovered action items to `TASKS.md`, always:
1. Show the user exactly what will be added
2. Wait for confirmation before writing
3. Follow the format conventions defined in the productivity plugin's task-management skill
