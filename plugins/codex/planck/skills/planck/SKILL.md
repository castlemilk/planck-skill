---
name: planck
description: Use when a user asks to inspect a Planck venture, start a venture or research project, configure onboarding, record evidence, or manage Planck tasks through MCP.
---

# Planck workspace

Use the connected Planck MCP server for workspace data and changes. If it is unavailable, point the user to [Planck setup](https://gamma-systems-pty-ltd-planck.apps.deephost.benebsworth.com/install) for their client's connection steps. Keep authentication in the client and browser. Never ask the user to paste a password, token, or OAuth callback into chat.

## Get oriented

1. Discover the connected server's tools and use their current input schemas. Clients may prefix tool names with the server name.
2. Call `list_businesses` with empty arguments to find ventures and research projects. Select by exact ID and ask if multiple workspaces match.
3. Use `get_business_overview` with `ventureId`, or `list_tasks` with `ventureId`, to establish the current state. Summarize the result with the IDs needed for follow-up.
4. If a requested operation needs more permission, explain the scope the client needs. `planck:read` supports inspection. `planck:operate` supports workspace actions. Ask the user to approve elevated access through their client, then retry the requested operation once.

## Start a venture or research project

1. Confirm the name, vertical, and purpose from the user's request. When available, use the `launch_new_venture` MCP prompt for a founding interview. Fetch `get_onboarding_catalog` with the selected `vertical` to see real blueprint IDs.
2. For a requested new workspace, call `create_business`. Use `vertical: "research"` for a research project and put the research question and corpus scope in `thesis`. A research project starts with a corpus, a brief, and a collection task.
3. Apply the user's chosen onboarding blueprints via `configure_onboarding` using the returned `ventureId` and relevant `resourceBlueprintIds` or `integrationBlueprintIds`. Report which external provider authorizations remain pending.
4. Verify the result with `get_business_overview` or `list_tasks`. Give the user the venture ID and concrete next actions.

## Work with sources and tasks

- Use `search_knowledge_graph` with a scoped `ventureId` and `query` to find evidence. For a research project, call `add_research_source` with `ventureId`, `title`, `url`, and optional factual `notes`. Record sources the user provides or that you have actually verified.
- Use `create_task` for a requested deliverable with acceptance criteria. Preserve verification gates when changing task status. When relevant, inspect `list_hitl_gates` and surface pending decisions for the authorized reviewer.
- If a mutation times out, check whether the record already exists before trying again. Keep human approvals and admin actions with the authorized operator.
