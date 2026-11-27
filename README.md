# Jutsu Unreal MCP

An Unreal Editor plugin that serves an MCP endpoint to a coding agent on the same machine. The
agent reads and edits assets as text, sets properties, calls functions, runs Python and console
commands, places actors, and plays and captures PIE. A free [Lite edition](#lite-edition) reads
everything and writes plain Blueprints and level actors.

## Install

1. Get **Jutsu Unreal MCP** on Fab and install it to your engine (Unreal Engine 5.5–5.8, Windows)
   through the Epic Games Launcher.
2. Open your project, enable **Jutsu Unreal MCP** in **Edit > Plugins** and restart the Editor.
3. The **Jutsu MCP** item in the status bar below the viewport shows the server: a green dot means
   it is running. Click it to change the port, copy the URL, or start, stop and restart the server.
4. Add the copied URL to your agent as a Streamable HTTP MCP server:

   ```text
   http://127.0.0.1:19782/mcp
   ```

The server listens on loopback only, with no authentication: any process on the machine can run
Python and console commands in the Editor through it. Do not expose the port through forwarding, a
proxy, a VPN or a container bridge.

## Lite edition

**Jutsu Unreal MCP Lite** is the free edition on Fab. It reads the whole project, writes plain Blueprints (actor,
component, object, function library and interface Blueprints), user-defined structs and enums, places and edits
actors on the open level, and plays and captures PIE. Widget Blueprints, materials, every other asset kind, project settings, Python, console
commands, imports and function calls are full-edition only: Lite reads those assets and its reply to a write names
the full edition. Its status-bar item reads **Jutsu MCP Lite**.

To move to the full edition, install it from Fab. It serves the same endpoint, port and tool names, so the agent's
configuration stays as it is. With both installed the Editor loads the full edition; Lite can then be removed.

## Agent skill

From version 8.0.0 the plugin teaches the agent itself: its `read_guide` tool serves the asset-text formats
and the working ways around common mistakes, a page at a time, for the installed version and engine.
Nothing needs installing beside the plugin.

For an older plugin version, [`using-jutsu-unreal-mcp`](using-jutsu-unreal-mcp/SKILL.md) holds the same
knowledge as an agent skill: copy the folder into your agent's skills directory (for Claude Code,
`~/.claude/skills/`).

## Support

Open a [GitHub Issue](https://github.com/davbludev/JutsuUnrealMcpPublic/issues) with your Unreal
Engine version, the status-bar state and port, the tool call, and the reply.

Jutsu Unreal MCP is an independent product and is not affiliated with, sponsored by, or endorsed by
Epic Games.
