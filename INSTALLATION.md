# Installation

CloudCAD AI MCP for SolidWorks is a Windows desktop program. The download is `CWMSolidWorksMCPSetup.exe` on the GitHub Releases page for this repository. Each release also publishes the SHA-256 of that file. Compare it before you run the setup.

The setup is per-user. It does not ask for an administrator. Files install under:

`%USERPROFILE%\CloudCadAi\SolidWorksMcp`

That folder holds `CWM.SolidWorks.Mcp.Host.exe`, `appsettings.json`, and the companion skills. The setup adds one Start menu shortcut, **CloudCAD AI MCP for SolidWorks Settings**, which opens the settings page. A later release upgrades the previous per-user install in place and keeps the folder already recorded on this PC. Older installs that still live under `%USERPROFILE%\CWM\SolidWorksMcp` (or another recorded path) stay there until you uninstall and install again.

## What the setup turns on

These options are selected by default:

| Option | What it does |
|---|---|
| CloudCAD AI MCP for SolidWorks | Installs the host. Required. |
| Register with Claude Desktop | Writes the `solidworks` server into Claude Desktop's config. |
| Register with Cursor | Writes the `solidworks` server into `%USERPROFILE%\.cursor\mcp.json`. |
| Register with Codex | Writes the `solidworks` server into `%USERPROFILE%\.codex\config.toml`. |
| Install companion skill | Copies every published skill into skill folders that already exist. |

Quiet install keeps those options on:

```text
CWMSolidWorksMCPSetup.exe /quiet
```

Turn one off with `RegisterClaude=0`, `RegisterCursor=0`, `RegisterCodex=0`, or `InstallSkill=0`. On a first install only, you can pick another folder with `InstallFolder="%USERPROFILE%\CloudCadAi\SolidWorksMcp"`.

**Engineering memory** stays off unless you select **Turn on engineering memory**, or pass `EnableMemory=1` on a quiet install. A later install keeps the choice already saved on this PC. After it is on, choose the memory folder and note approval policy in [Settings](README.md#settings).

## After install

Reload MCP servers in Cursor, or restart Cursor. Restart Claude Desktop. The server name is `solidworks`.

To check your license, open **CloudCAD AI MCP for SolidWorks Settings** from the Start menu. Under **Installation Details**, you can see the license status and trial expiry when available. If support asks for your ID, select **Email Install ID**. That opens a draft to sales@cloudcadai.com with the ID filled in. **Copy Install ID** is there if you would rather paste it yourself. The shortcut works even if your MCP client cannot start the server.

The registered command is:

`C:\Users\<user>\CloudCadAi\SolidWorksMcp\CWM.SolidWorks.Mcp.Host.exe`

Claude Code does not read the Claude Desktop config. Add the same exe yourself:

```text
claude mcp add solidworks -- "C:\Users\<user>\CloudCadAi\SolidWorksMcp\CWM.SolidWorks.Mcp.Host.exe"
```

You can register or copy skills again from the installed host:

```text
CWM.SolidWorks.Mcp.Host.exe --register
CWM.SolidWorks.Mcp.Host.exe --install-skill
```

`--install-skill` leaves a missing `.cursor`, `.codex`, or `.claude` folder alone. Open Claude Desktop once, while signed in, before installing skills there, then restart Desktop.

## Requirements

- Windows x64
- SolidWorks, for tools that change or read the open model
- No separate .NET install. The setup contains the runtime the host needs

`search_api` can look up the reflected SolidWorks API without a running SolidWorks process. Modeling tools need SolidWorks.

## Remove

Uninstall CloudCAD AI MCP for SolidWorks from Windows settings. That removes the program folder and, for each option that was installed:

- the `solidworks` entry from Claude Desktop, Cursor, and Codex
- each companion skill copied into Cursor, Codex, Claude Code, and Claude Desktop Cowork spaces, including the matching Cowork manifest entries

Other skills and other MCP servers stay. A Claude Code server added with `claude mcp add` stays, because the setup does not write that entry.
