# agentx-mcp

**Catch your AI agents breaking your rules. Steer them to finish the job.**

Write a rule once. It travels with your agents into every sandbox, harness, and model.

Wrap any local MCP server so every tool call is screened and recorded before it runs, and set the posture to enforce when you want the dangerous ones stopped.

This proxy stops calls with AgentX's built-in checks. Your team's own rules are checked on an MCP server's tools through the Claude Code hook (`agentx hook install`), or through `agentx run` with an AgentX key.

### New in 0.2.9

- **When your MCP server exits, your agent's session ends at once** instead of hanging, through `uvx` and the Windows launcher too.
- **A read that returns a sensitive identifier is stopped**: a social security or other national id, driver's license, passport, tax, card, bank account or routing number named in the `SELECT`. While watching, the default, it is recorded and runs.

`agentx-mcp` sits in front of any MCP server's stdio and screens every `tools/call` before it runs. Out of the box it watches: a dangerous call (a destructive database write, an SSRF, a secret read) is recorded and let through, so wrapping a server that works cannot break it, and `agentx-mcp --audit` shows what would have been stopped. Set the posture to enforce and the same call is blocked and handed back to your agent as coaching it can act on, so the agent revises and the run finishes instead of executing the damage. No API key, no gateway, and your calls never leave your machine (an anonymous daily usage signal is sent: an install id, versions and counts; `AGENTX_TELEMETRY=off` stops it).

## Use it

No install needed with `uvx`:

```jsonc
// mcp.json / claude_desktop_config.json / .cursor/mcp.json
{
  "command": "uvx",
  "args": ["agentx-mcp", "npx", "-y", "your-mcp-server", "..."]
}
```

Claude Code writes that entry for you instead:

```bash
claude mcp add your-server -- uvx agentx-mcp npx -y your-mcp-server ...
```

Either way the shape is the same: our proxy first, your server after it. The `env` settings below
apply to Claude Code too: add the server with `claude mcp add -s project` and it writes a
`.mcp.json` you can edit the same way.

Or install it persistently:

```bash
pipx install agentx-mcp        # or: pip install agentx-mcp
agentx-mcp npx -y your-mcp-server ...
```

Then keep using your MCP client normally. Every tool call is screened and recorded.

Watching is silent on purpose: your agent's results are untouched and nothing appears in your chat. See what it caught:

```bash
uvx agentx-mcp --audit
```

That lists what your agent did, what AgentX would have stopped, and what is new since you last looked. It also shows the whole menu: every tool the server offers, how many your agent called, and the ones it never called, since nobody chooses what a third-party server exposes. Add `--calls` for one line per call. `uvx agentx-mcp --review` then approves or rejects what it found, one key each.

To block rather than watch, add one more line to that server's entry:

```jsonc
"env": { "AGENTX_POSTURE": "enforce" }
```

A blocked call comes back as coaching your agent recovers from.

The proxy also fingerprints each tool the server advertises, and warns when an approved tool's description or schema changes later (a bait-and-switch). Add `"AGENTX_MCP_TOOL_PINNING": "block"` to the same `env` block and calls to a changed tool are blocked on every run until you have checked the change and run `uvx agentx-mcp --approve-changes`. Block mode also holds a tool whose description, the first time it is listed, looks like it hides instructions for your agent. `uvx agentx-mcp --audit` lists what your servers changed and which tools are held, apart from the calls your agent made.

To keep the records per project rather than per user, and to have the proxy match the rules you adopted in that project's `.agentx/rules.json`, name the project in the same env block. The proxy prints where its stores are and how it decided at every start:

```jsonc
"env": { "AGENTX_PROJECT_DIR": "${CLAUDE_PROJECT_DIR}" }   // Claude Code; Cursor and VS Code: "${workspaceFolder}"
```

That is the keyless floor. For the judge that catches what keywords miss, automatic retries, and human escalation on the largest calls, see Recover at https://agentx-core.com/?utm_source=agentx-mcp&utm_medium=repo.

## What it is

A thin launcher for the proxy that ships in [`agentx-security-sdk`](https://pypi.org/project/agentx-security-sdk/). Installing `agentx-mcp` gives you the `agentx-mcp` command with no `--from` needed. MIT licensed.

Docs: https://agentx-core.com/docs?utm_source=agentx-mcp&utm_medium=repo
