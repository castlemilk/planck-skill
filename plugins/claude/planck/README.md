# Planck Skill and MCP

Install Planck in Codex, Claude Code, Cursor, or VS Code to work with ventures, research projects, tasks, and evidence. Use a Google account approved for your Planck workspace to authorize MCP.

## Install the skill

```sh
npx skills add castlemilk/planck-skill --skill planck
```

Choose your agent when prompted. Add `--agent codex --yes` for a non-interactive project install. Use `claude-code`, `cursor`, or `github-copilot` for those clients.

## Install the skill and MCP together

### Codex

```sh
codex plugin marketplace add castlemilk/planck-skill
codex plugin add planck@planck-tools
```

### Claude Code

```sh
claude plugin marketplace add castlemilk/planck-skill
claude plugin install planck@planck-tools
```

Reload your client after installing. If you extracted an archive of this repository, use the extracted directory in place of `castlemilk/planck-skill` in the marketplace add command.

## Connect MCP separately

Use the Planck workspace URL below as a remote Streamable HTTP server:

```text
https://gamma-systems-pty-ltd-planck.apps.deephost.benebsworth.com/api/mcp
```

Open a new session and ask, “List my Planck ventures and research projects.” The agent should discover and call `list_businesses`. Read access is the default. Workspace writes require approval for `planck:operate`.

[Install guide, editor buttons, and troubleshooting](https://gamma-systems-pty-ltd-planck.apps.deephost.benebsworth.com/install)
