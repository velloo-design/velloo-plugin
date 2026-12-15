# Velloo plugin

**Decide the design with your agent.**

[Velloo](https://velloo.design) is an open-source design canvas for you, your team and your
coding agent. Explore directions worth building, decide them with your team, and build the
one you choose from your app's own components.

<p align="center">
  <a href="https://velloo.design/docs/quickstart/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/directions-dark.webp">
      <img src="./assets/directions.webp" alt="Three directions for the landing page of Podnotes, an app that turns podcast episodes into show notes. Each has a mood board above a full-page mock; the first, Audio to page, is circled by hand and marked 'keep!'." width="100%">
    </picture>
  </a>
</p>

This plugin adds Velloo's MCP server, skills and commands to the agent you already use.

## Install

**Claude Code**

```bash
claude plugin install velloo --marketplace velloo-design/velloo-plugin
```

**Codex**

```bash
codex plugin marketplace add velloo-design/velloo-plugin
codex plugin add velloo@velloo-plugin
```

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

**Grok Build**

```bash
grok plugin install velloo-design/velloo-plugin --trust
```

`--trust` lets Grok start the plugin's MCP server.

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

1. In your app's folder, ask your agent to **set Velloo up for this app**. If the project has
   no design yet, the agent asks you, then creates one with `velloo init`. It brings in your
   theme and fonts, checks that your components render, and proposes a design language for you
   to approve.
2. Ask for what you came for:

   > Start a sketchbook for the landing page. Show me three directions before you build
   > anything.

   The sketchbook is where your agent tries ideas before it writes any code: a brief from
   your app, directions with their own colours, type and layout, and a mood board and
   full-page mock for each.
3. Keep the one you like. Your agent designs it as a real screen from your components, then
   builds it in your app.

Drawing images and sharing use a free Velloo Cloud account; the rest works without one.
[Quickstart →](https://velloo.design/docs/quickstart/)

## Commands

For agents that load a plugin's commands, such as Claude Code. Asking in your own words works
anywhere.

| Command | What it does |
|---|---|
| `/velloo:setup` | Set Velloo up for this app |
| `/velloo:sketchbook` | Explore directions, mood boards and page mocks before building |
| `/velloo:design` | Design a screen or flow on the canvas |
| `/velloo:implement` | Turn a design into code in your app |
| `/velloo:review` | Get an independent review of your screens (not in Gemini CLI) |

## Good to know

- **Node.js 18 or newer** is the only requirement. The plugin runs Velloo 0.11.1 from
  npm through `npx`; the first start downloads it.
- **If your npm holds back new releases** (`min-release-age`), the server runs the newest one
  your setting allows, back to 0.11.0, and moves to 0.11.1 once that is old enough. Claude
  Code, Grok Build and other agents that read Claude Code's plugin format ask for exactly
  0.11.1, so there the server starts once your setting allows that version.
- **Add the CLI for the terminal.** The plugin puts no `velloo` on your `PATH`. For
  `velloo run`, `login`, `publish` and `upgrade`, run `npm install -g velloo@0.11.1`, and
  keep the two on the same version.
- **One setup per agent.** If you already ran `velloo connect` for an agent, it wired the same
  server into that agent's config. Use one or the other, so Velloo's tools aren't loaded twice.

This is version 0.11.1. The plugin is generated from
[velloo-design/velloo](https://github.com/velloo-design/velloo) on every release; open issues
and pull requests there.

## What it runs and sends

- **On your machine:** the MCP server, and a canvas it serves to your browser on
  `127.0.0.1`. Designs are files in your project, or under `~/.velloo` if you choose to
  keep them outside it. There are no hooks, no account is needed, and there is no telemetry.
- **Your app's components:** the canvas loads them from your project and runs them in your
  browser, so a design shows the real ones.
- **Your coding agent:** the canvas's Agent tab starts the Codex, Claude Code or other agent
  already installed on your machine, only when you start a session there. Velloo never
  answers an approval request for you; only its own tools are approved in advance.
- **Web pages:** comparing a screen with your running app, or capturing a page, opens the
  address you or your agent gives in a browser on your machine.
- **npm:** `npx` downloads the [`velloo`](https://www.npmjs.com/package/velloo) package.
  Velloo checks for a new release at most once a day, anonymously;
  `VELLOO_DISABLE_UPDATE_CHECK=1` turns that off.
- **Google Fonts:** a design whose theme uses a Google font loads it from there.
- **A headless browser**, for screenshots, is downloaded only when you run
  `velloo browser install`.
- **Velloo Cloud:** optional, and used only once you sign in: to publish a design you choose
  to share, read the comments on it, generate images, or send feedback you approved.

## License

Apache-2.0. The Velloo name and mark are trademarks and are not covered by the license; see
[TRADEMARK.md](https://github.com/velloo-design/velloo/blob/main/TRADEMARK.md).
