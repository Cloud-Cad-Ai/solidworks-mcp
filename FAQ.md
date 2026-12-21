# FAQ

## Where is the source?

This is a public distribution repository. The C# implementation is not published here. Releases contain the installer. The `skills/` folder contains the companion skills copied from the product.

## Can it turn a 2D drawing, STEP, or STL into editable 3D?

Yes. Ask it to rebuild a native SolidWorks part or assembly from a 2D drawing (or clear orthographic views), or from an open STEP or STL, as feature-based geometry you can edit—not only a single imported body. Quality tracks the prompt and the source: paths, units, critical dimensions, thickness, and design intent all help. Examples are in [EXAMPLES.md](EXAMPLES.md#convert-2d-drawings-and-stepstl-into-3d).

## Which clients can connect?

Claude Desktop, Claude Code, Cursor, and Codex on the same PC. Each one starts the local exe and talks to it on standard input and output.

ChatGPT Work cannot use this host. It calls remote MCP and does not read the local Codex config or the local skill folders. Use Codex on the same PC.

## Does the setup need administrator rights?

No. Install and upgrade are per-user, under `%USERPROFILE%\CloudCadAi\SolidWorksMcp`.

## Where do I find my Install ID?

1. Sign in to the Windows account you use for SolidWorks MCP.
2. Open **CloudCAD AI MCP for SolidWorks Settings** from the Start menu.
3. Under **Installation Details**, select **Email Install ID**. That opens a draft to sales@cloudcadai.com with the ID filled in. Nothing is sent until you send the message. **Copy Install ID** is there if you would rather paste the ID yourself. If your browser blocks copying, press **Ctrl+C** to copy the selected ID.

Send the ID privately to support. You don't need to send your Windows identifiers, license file, or settings page URL. The page also shows your license status and the trial expiry in UTC when available.

## Do different clients use the same license?

Yes, when they run under the same Windows account on the same PC. A different Windows account or a different PC has its own Install ID. Reinstalling on the same PC under the same account does not reset the trial.

## What gets sent off this computer?

The host sends the Install ID, Windows machine ID, Windows user security identifier (SID), and product code to the license service. It also sends usage data such as versions, MCP client name, tool name, outcome, duration, and the API member name for `invoke` and `describe_api`. It does not send prompts, file paths, model data, or tool arguments to that service. See [PRIVACY.md](PRIVACY.md).

## When does my trial start?

The trial starts the first time the host runs. No card is required. When the trial ends, the host opens a payment page. In the last three days it can offer to add a card without stopping the tools. Reload the MCP client after you finish on that page.

## How do new skills show up here?

Skills are added in the CloudCAD AI MCP for SolidWorks product as `skill/<name>/SKILL.md`. The product copies every such folder into `skills/` in this repository, and the installer copies those same folders onto a computer. A skill that exists only in this repository is replaced the next time that copy runs.

## Why are there two release files?

`CWMSolidWorksMCPSetup.exe` is the Windows setup. It installs the host, can register Claude Desktop, Cursor, and Codex, and can copy the skills.

`solidworks.mcpb` is the package the MCP registry can install. The registry listing does not replace this repository or the setup. Publish the registry metadata only after that `.mcpb` file and its SHA-256 exist on a GitHub Release.

## Which version is this?

The host version packaged today is `0.1.6`. The changelog in this repository tracks what each public release contains.
