# CloudCAD AI MCP for SolidWorks

**Control SolidWorks with the AI assistant you already use.**

Connect Claude Desktop, Cursor, or Codex to SolidWorks and automate supported modeling, inspection, and engineering tasks using natural language. The server runs on the same Windows PC as SolidWorks. The installed write policy runs a change without a dialog. [Settings](#settings) shows how to require a Yes/No dialog before a write.

   **[Install CloudCAD AI MCP for SolidWorks](INSTALLATION.md)** · **[Product page, free trial and pricing](https://www.cloudcadai.com/product/solidworks-mcp/)** · **[See Daksh CWM](https://dakshcwm.com/)**

CloudCAD AI MCP for SolidWorks is a local MCP server. Your assistant starts one process, named `solidworks`, and talks to the open session in plain language. Companion skills tell that assistant which supported call to make.

This repository publishes the installer, release notes, and companion skills. The server source stays with [Cad Workflow Manager](https://dakshcwm.com/). See the [license](LICENSE), [terms and conditions](TERMS.md) and [privacy notice](PRIVACY.md).

## What you can ask it to do

Ask in the units you already use. The companion skill converts lengths and angles for the tools that need meters and radians.

**Model.** Create and edit the open part: sketches, extrudes, holes, patterns, shells, dimensions, relations, fillets, and sheet metal. Rebuild and save when the step is done.

**Convert into editable 3D.** Turn a 2D drawing (or clear orthographic views) into a native SolidWorks part or assembly. Open a STEP or STL and rebuild it as feature-based SolidWorks geometry you can edit—not only an imported dumb solid. The clearer the source and the prompt, the better the result: dimensions, units, material thickness, design intent, and what must stay parametric all help. Sample conversion prompts are in [EXAMPLES.md](EXAMPLES.md#convert-2d-drawings-and-stepstl-into-3d).

**Inspect.** Read the model before you trust it: mass properties, feature errors, What’s Wrong, interference, section views, a captured view, assembly structure, and the BOM.

**Finish the engineering step.** Export a drawing to PDF or DXF, write STEP from a save, and set units and custom properties. Look up a SolidWorks API member and its signature before the assistant calls it.

The `solidworks-bridge-tool-selection` skill records which calls work through this server. A call that needs a macro waits until you agree. More sample prompts are in [EXAMPLES.md](EXAMPLES.md).

## How a request runs

1. You ask Claude Desktop, Cursor, Codex, or Claude Code in ordinary language.
2. The assistant calls the local server. One process keeps one session.
3. With the installed write policy (`trusted`), a write runs without a dialog. Set `WritePolicy` to `approve` in [Settings](#settings) when you want a Yes/No dialog. **No** leaves the model unchanged.
4. The assistant reads that result, then continues. After a major feature it can capture the view and quote the feature names and mass from the tool result.

Reads such as API lookup can run with SolidWorks closed. Modeling and inspection use the SolidWorks session on that PC.

## Clients

| Client | How it connects |
|---|---|
| Claude Desktop | The setup writes the `solidworks` server into Claude Desktop’s config. |
| Cursor | The setup writes it into `%USERPROFILE%\.cursor\mcp.json`. |
| Codex | The setup writes it into `%USERPROFILE%\.codex\config.toml`. |
| Claude Code | Add the same installed exe yourself. The command is in [INSTALLATION.md](INSTALLATION.md). |

ChatGPT Work calls remote MCP. Use Codex on the PC where SolidWorks is open. Client questions are in [FAQ.md](FAQ.md).

## Install

Download `CWMSolidWorksMCPSetup.exe` from the Releases page for this repository, and compare the published SHA-256 before you run it.

The setup installs for the current user, under `%USERPROFILE%\CloudCadAi\SolidWorksMcp`. By default it registers Claude Desktop, Cursor, and Codex, and copies the companion skills into skill folders that already exist.

   The free trial starts the first time the host runs, with no card required. Pricing and plans are on the [CloudCAD AI MCP for SolidWorks product page](https://www.cloudcadai.com/product/solidworks-mcp/).
   

Full steps, quiet-install switches, and how to remove the registration are in [INSTALLATION.md](INSTALLATION.md).

## Settings

Open **CloudCAD AI MCP for SolidWorks Settings** from the Windows Start menu, or ask your assistant to run `open_settings`. The page opens locally in your browser.

**Need help with your license?** Under **Installation Details**, check the license status and trial expiry. If support asks for your Install ID, select **Email Install ID**. That opens a draft to sales@cloudcadai.com with the ID filled in, and sends nothing until you send it. **Copy Install ID** is there if you would rather paste the ID yourself. You can copy it even when the license service is offline.

**Engineering memory** stays off until you turn it on in setup or in Settings. It keeps project facts and notes on this PC. In Settings, choose the memory folder, change how notes are approved, or review proposed notes.

After changing settings, select **Save** and reload the MCP server in your client. You don't need to save or reload to copy or email the Install ID.

### Configuration files

The settings page saves your overrides in `%USERPROFILE%\CWM\SolidWorksMcp\appsettings.user.json` by default. These take precedence over the installed defaults in `%USERPROFILE%\CloudCadAi\SolidWorksMcp\appsettings.json`.

The main installed defaults are:

```json
{
  "SessionCad": {
    "AttachToRunningSolidWorks": true
  },
  "SolidWorksMcp": {
    "WritePolicy": "trusted",
    "ToolProfile": "full",
    "MaxToolCalls": 0
  }
}
```

The copy on disk may include a `//` comment after `MaxToolCalls`. The host accepts that comment. You can delete it.

A missing key uses the fallback in its table. A value the host does not recognize uses that same fallback.

### Attach to SolidWorks

`SessionCad` → `AttachToRunningSolidWorks`

| Value | What happens |
|---|---|
| `true` | When the server starts, it attaches to a SolidWorks instance that is already running. This is the installed value. |
| `false` | The server does not attach at startup. |

If the key is missing, the host uses `false`.

### Write policy

`SolidWorksMcp` → `WritePolicy`

| Value | What happens |
|---|---|
| `approve` | A write shows a Yes/No dialog. **No** leaves the model unchanged. |
| `read-only` | Write tools are refused. `readonly` is the same value. |
| `trusted` | Write tools run without the dialog. This is the installed value. |

If the value is empty or unrecognized, the host uses `approve`.

### Tool list

`SolidWorksMcp` → `ToolProfile`

| Value | What happens |
|---|---|
| `full` | The client sees the full tool list. This is the installed value. |
| `modeling` | Part modeling only. Drawings, sheet metal, assembly, BOM, export, and file admin stay hidden, and a call to one of them is refused. |

If the value is empty or unrecognized, the host uses `full`. Cursor sends every enabled tool on each turn, so `modeling` is the switch that shrinks that list. A part-modeling prompt is in [EXAMPLES.md](EXAMPLES.md).

### Tool-call limit

`SolidWorksMcp` → `MaxToolCalls`

| Value | What happens |
|---|---|
| `0` | No limit for that host process. This is the installed value. |
| A positive whole number, for example `30` | That many tool calls run. The next call is refused. Start a new chat or reload the MCP server to reset the count. |

A negative number is treated as `0`. A refused call does not count: a tool hidden by the profile, a `read-only` refusal, or **No** on the confirmation dialog.

## Try a prompt

The server name in the client is `solidworks`.

> Extrude the selected sketch 12 mm and tell me the mass.

> What is wrong with the open part?

> Walk this assembly, extract the BOM, and check for interference.

> From this 2D drawing, build a native SolidWorks part. Use the dimensions on the views; ask me before you invent any missing size.

> Open this STEP (or STL) and rebuild it as editable SolidWorks features. Keep the overall size and main faces; tell me what stays approximate.

> Export the active drawing to PDF.

> Look up the SolidWorks API member for this call and show the signature first.

The installed write policy is `trusted`, so the extrude, the save, and the export run without a dialog. `approve` waits for your Yes. `read-only` refuses writes. Change those values in [Settings](#settings). A part-modeling-only tool list is described in [EXAMPLES.md](EXAMPLES.md).

## Companion skills

Skills live in [skills/](skills/README.md). They teach the assistant how to drive the open model, look up the API, size a part, build an assembly, and turn a finished conversation into a procedure. The server itself ships in the installer.

The installer copies every published skill into Cursor, Codex, Claude Code, and an existing Claude Desktop Cowork space. Edit skills in the CloudCAD AI MCP for SolidWorks product. The product copies them into this repository.

## Engineering review and privacy

Back up your files before allowing changes. AI-generated models and calculations are not certified designs. Have a qualified person independently verify dimensions, tolerances, materials and safety before release or manufacture.

The host runs locally and sends identifiers and usage data to the license service. Your AI client may send prompts, screenshots and other tool results to its provider. Check your organization's confidentiality requirements before connecting it to a project. See [PRIVACY.md](PRIVACY.md) for details.

## When the job has to run the same way every time

CloudCAD AI MCP for SolidWorks is the conversation with the model that is open.

[Daksh CWM](https://dakshcwm.com/) is the workflow product from the same team, for the release work a team repeats: PDF, DXF, and STEP exports, file names, folders, and approvals, on the SolidWorks files you already have. Engineers lay out those steps in a visual builder and run them with a desktop agent.

Use CloudCAD AI MCP for SolidWorks for the model that is open. Use Daksh CWM when those release steps need to run the same way for the whole team.

**[See Daksh CWM](https://dakshcwm.com/)** · **[Workflow features](https://dakshcwm.com/features/)** · **[Plans](https://dakshcwm.com/pricing/)** · [sales@cloudcadai.com](mailto:sales@cloudcadai.com)

## In this repository

- [INSTALLATION.md](INSTALLATION.md) — setup, registration, requirements
- [EXAMPLES.md](EXAMPLES.md) — prompts, units, write policy, tool profile
- [FAQ.md](FAQ.md) — source, clients, privacy, versions
- [skills/](skills/README.md) — companion skills
- [LICENSE](LICENSE) — permitted use and restrictions
- [TERMS.md](TERMS.md) — subscriptions, transfers, cancellations and refunds
- [PRIVACY.md](PRIVACY.md) — local storage, licensing data and AI providers
- [CHANGELOG.md](CHANGELOG.md) — what each public release contains
- [SECURITY.md](SECURITY.md) — how to report a vulnerability

GitHub’s MCP Registry is a discovery page. The registry package is an `.mcpb` file on a GitHub Release. `server.example.json` shows the shape of that metadata. Publish it only after the real `.mcpb` asset and its SHA-256 exist.
