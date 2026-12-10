# Velloo plugin

[Velloo](https://velloo.design) is a local design canvas for your coding agent. The agent
composes screens from your app's own components, you compare and comment on them side by
side, and the one you choose goes back to the agent as code in your app's idiom.

This plugin adds Velloo's skills, commands and MCP server to your agent. It is generated
from [velloo-design/velloo](https://github.com/velloo-design/velloo) on every release;
open issues and pull requests there. This is version 0.11.0.

## Install

**Claude Code**

```bash
claude plugin install velloo --marketplace velloo-design/velloo-plugin
```

**Codex**

```bash
codex plugin marketplace add velloo-design/velloo-plugin
```

Then install Velloo from `/plugins`.

**GitHub Copilot CLI**

```bash
copilot plugin install velloo-design/velloo-plugin
```

In VS Code, run **Chat: Install Plugin from Source** and enter `velloo-design/velloo-plugin`.

**Cursor**: in the agent chat, run `/add-plugin https://github.com/velloo-design/velloo-plugin`.

**Gemini CLI**

```bash
gemini extensions install https://github.com/velloo-design/velloo-plugin
```

**Antigravity**

```bash
agy plugin install https://github.com/velloo-design/velloo-plugin
```

**Factory Droid**

```bash
droid plugin marketplace add velloo-design/velloo-plugin
droid plugin install velloo@velloo-plugin
```

**Any agent that reads skills** (Amp, opencode, Zed and others):

```bash
npx skills add velloo-design/velloo-plugin
```

Skills alone don't start the MCP server; run `npx velloo connect` in your project to wire
it into your agent.

## Get started

The MCP server runs `npx -y velloo@0.11.0 mcp`, so Node.js 18 or later is the only
requirement; the first start downloads Velloo. In your project, ask your agent to
**set up Velloo for this app** (`/velloo:setup` where your agent has commands). When the
project has no design yet, the agent asks you, then creates one with `velloo init`.

If you already ran `velloo connect` for an agent, it wired the same server into that
agent's own config. Use one or the other there, so the agent doesn't see Velloo's tools
twice.

## License

Apache-2.0. The Velloo name and mark are trademarks and are not covered by the license; see
[TRADEMARK.md](https://github.com/velloo-design/velloo/blob/main/TRADEMARK.md).
