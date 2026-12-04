# Rhino MCP

**AI assistants that work with the documents open in Rhino 7, 8 and 9 (WIP) — and with .3dm files.**

Rhino MCP is an [MCP](https://modelcontextprotocol.io) server for Windows. Claude, ChatGPT, Cursor, VS Code, Gemini, Codex and
other AI assistants use it to read and work with the documents open in Rhino on your PC, through a small Rhino plug-in that
only programs of your own Windows account can reach, and to read, check, compare and write .3dm files without Rhino.

**Status:** new. Its read and write self-tests pass in Rhino 7.38, 8.37 and 9.1 WIP; nothing is yet recorded as verified, and
hands-on checks are still to do. Rhino 9 is McNeel's WIP and runs the Rhino 8 build of the plug-in.

**Download:** [the latest release](https://github.com/SHMH-MCPs/rhino-mcp-releases/releases/latest) — run
`Rhino-MCP-Setup.exe` from it (no administrator rights needed). Close Rhino first; setup registers the plug-in with each
Rhino 7, 8 and 9 it finds, and connects your AI assistants.

## What it does
- **Documents:** new, open, save (only when you ask), units, tolerances, notes, user text, undo
- **Objects and geometry:** list, find, select, attributes; create curves, surfaces, solids, meshes and SubD; edit, Booleans,
  transforms, analysis (validity, lengths, areas, volumes, intersections, clearances)
- **Organisation:** layers, layer states, blocks, materials, views and view capture, annotations and hatches, layouts and PDF,
  import and export
- **.3dm files without Rhino:** summary, objects, layers, audit, differences between revisions, writing a copy

Every change is one undo step and is read back; deleting and overwriting always ask first.

## Install with an AI agent

Claude Code, Codex, Cursor, Gemini CLI, Cline or any AI assistant that can run commands on your Windows PC can install
Rhino MCP for you, unattended and without administrator rights. Paste this into it:

> Install Rhino MCP on this Windows PC for me, following https://aecomcps.com/install/rhino.md. Then tell me what to restart.

The steps it follows are in [llms-install.md](llms-install.md) (also at https://aecomcps.com/install/rhino.md). You then
sign in once in the window that opens and restart your AI assistant.
