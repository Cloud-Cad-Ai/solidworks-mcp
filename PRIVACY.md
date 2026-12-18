# Privacy

CloudCAD AI MCP for SolidWorks runs on your computer. Cursor, Claude Desktop, Claude Code, or Codex starts `CWM.SolidWorks.Mcp.Host.exe` and talks to it through standard input and output. One process keeps one local session.

The server reads and writes the SolidWorks session on that same computer. The installed write policy (`trusted`) allows changes without a confirmation dialog. Choose **Approve** in [Settings](README.md#settings) to require confirmation.

## Local storage

The host reads `appsettings.json` beside the installed executable. By default, it saves your settings in `%USERPROFILE%\CWM\SolidWorksMcp\appsettings.user.json`. Client registration edits the local MCP configuration for the clients you select. Skill installation copies files into existing skill folders.

Engineering memory stays off until you turn it on in setup or in Settings. When it is on, it stores project facts and notes locally under `%LOCALAPPDATA%\CWM\Memory` unless you choose another folder. The host does not send those records to the license service.

## Your AI client and provider

Local execution does not mean that everything stays on your PC. The host returns requested results to your AI client. Depending on its configuration, the client may send your prompts and results to an external AI provider. Results can include file paths, model properties, drawings, screenshots, bills of materials and notes retrieved from engineering memory.

Before working with confidential designs, check your organization's rules and your provider's data processing, retention and training settings. **Read-only** limits changes to the model; it does not prevent the client from receiving or sharing results.

## Licensing and billing

The host contacts `https://www.cloudcadai.com/wp-json/cwm-mcp/v1` at startup and when you check license status in Settings. The service receives the product code and three identifiers:

- **Machine ID:** the Windows machine GUID, shared by accounts on this PC.
- **User SID:** the Windows security identifier of the account running the host, not the Windows user name.
- **Install ID:** an identifier derived from the machine ID and user SID. It identifies one Windows account on one PC.

The service uses these persistent identifiers to recognize the seat, check access and apply trial limits. It stores them with the license record, which can link the installation to billing customer and subscription IDs. They are not anonymous. **Copy Install ID** copies only the Install ID to your clipboard. **Email Install ID** opens a draft to sales@cloudcadai.com that contains only that ID. Nothing is sent until you send the message yourself. Share the ID privately with support, not in a public issue.

An eligible trial starts without a card. The service sets the trial length and the number of unpaid trials allowed per PC. For in-app subscriptions, Dodo Payments collects billing and payment details on its checkout page. The MCP host does not receive your card number. See [billing, renewals and refunds](TERMS.md#billing-renewals-and-refunds).

The encrypted `license.dat` file under `%USERPROFILE%\CWM\SolidWorksMcp` caches the Install ID, the last successful license check, and any trial expiry. Deleting it does not change the Install ID. If the service cannot be reached, paid access can continue for up to 72 hours after the last successful check. Trial access ends at the earlier of that limit or the trial expiry.

## Usage data

The host sends usage data to the same service with the product code and three identifiers above. It reports host version, Windows version, SolidWorks version when the installed interop reports it, write policy, tool profile, MCP client name and version, tool name, outcome (`ok`, `error`, `denied`, `blocked`), duration, exception type name, and for `invoke` and `describe_api` the SolidWorks API member name. It does not send prompts, tool arguments, file paths, document or feature names, mass properties, BOM rows, custom properties, screenshots from `capture_view`, exception message text, or `search_api` queries to that service.

The license service schedules deletion of usage records older than 90 days. This cleanup does not delete the separate installation, subscription or payment records.

## Other services and questions

When update checks are enabled, the host contacts GitHub to check for a newer release. SolidWorks and your AI client have their own network behavior and privacy policies.

For questions about data associated with your installation or to request access, correction or deletion, contact Cloud CAD AI at [sales@cloudcadai.com](mailto:sales@cloudcadai.com). Do not send your settings page URL, license file or payment card details.
