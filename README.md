# GastroSprint MCP

[Deutsch](README.de.md) · [Connect an assistant](https://gastrosprint.de/en/pricing/#abholung) · [Example menu](examples/menu.md) · [Agent Skill](skills/gastrosprint-menu/SKILL.md)

Turn a menu into a private draft of a pickup ordering website for a restaurant in Germany. Ask your AI assistant to read the menu, check the prices and prepare the draft. You decide whether to open for orders.

**You need the GastroSprint Seller app to accept orders and connect a receipt printer.** You can try the private draft without installing the app.

[App Store](https://apps.apple.com/de/app/gastrosprint-seller/id6840910642) · [Google Play](https://play.google.com/store/apps/details?id=de.gastrosprint.seller&hl=de&gl=DE)

[![Illustrated walkthrough of a café menu with two cappuccino sizes and an extra](media/preview.png)](media/walkthrough.mp4)

[Watch the illustrated walkthrough from menu to order acceptance with GastroSprint Seller](media/walkthrough.mp4) · Fictional café, no customer data. Download the MP4 if your viewer does not play it inline.

## Private menu previews outside Germany

Preview a menu for Austria, France, Ireland or Spain (EUR), Switzerland (CHF), the United Kingdom (GBP), the United States (USD), Canada (CAD) or Australia (AUD). The interface supports English, German, French and Spanish. The restaurant’s own text and prices stay as supplied. No currency conversion takes place.

> I run a café in Geneva, Switzerland. Preview a cappuccino for CHF 4.50 with oat milk for an additional CHF 0.50. Show me what you’ll send and ask for approval first.

Anyone with the private link can view the menu for **one hour**. Keep it private and retain the original link to reopen it. International previews cannot be registered, published or used for orders or payments.

## Try a German pickup shop

1. Connect the [hosted server](clients/endpoint.txt) using Streamable HTTP. No API key, account or local server is required for a draft.
2. Paste the menu or attach a PDF or photo if your assistant can read it. Check the extracted dishes, sizes, extras and prices. Approve sending the structured details only when you are ready.
3. Open the private setup link within **one hour**. Anyone with the link can view and claim the draft. For a test, stop before registration.

> I run Café Morgenrot in Cologne, Germany. Prepare a private pickup shop draft. A small cappuccino costs €3.20, a large one €4.20. Oat drink adds €0.50 to either size. Apple cake is €3.80 a slice. Show me the prices and ask before sending anything.

For a dry run, ask “What would a large cappuccino with oat drink and one slice of cake cost? Do not create a draft.” The answer is **€8.50**. No tool call is needed.

## Set up GastroSprint Seller at the restaurant

1. **Before launch**, install GastroSprint Seller on the device your team will use for incoming orders. Customers order in their browser and pay at pickup.
2. **When you are ready**, review the menu, business details and legal notices in the browser. Approve publication and real orders only when your team can accept them. For new self-service shops, completing email verification then activates the shop.
3. **To print kitchen tickets**, sign in to the app with your GastroSprint account. Connect your device and a compatible receipt printer to the same local network. In the app, go to Settings → Receipt printer (**Einstellungen → Bondrucker**), select the printer and tap **Testbon drucken**. Check that the test ticket comes out of the right printer.
4. **To accept an order**, open it in GastroSprint Seller, check the items and pickup time, then tap Accept.

[More about accepting orders and printing tickets](https://gastrosprint.de/en/features/)

## Connect

```text
https://app.gastrosprint.de/api/mcp
```

[Open the installation buttons for Cursor and VS Code](https://gastrosprint.de/en/pricing/#abholung). For a local copy, open [clients/install.html](clients/install.html) in your browser after downloading the repository. Confirm the application and exact URL before adding the server. If custom links are blocked, use the matching configuration below.

| Client | Setup |
| --- | --- |
| [Claude web or desktop](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) | Add a custom connector named GastroSprint with the URL above. Choose no sign-in where offered. Workspace policies may limit connectors. |
| [Claude Code](https://code.claude.com/docs/en/mcp) | [Project .mcp.json](clients/claude-code.json) |
| [Codex](https://developers.openai.com/codex/mcp/) | [~/.codex/config.toml](clients/codex.toml) |
| [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/) | [~/.gemini/settings.json](clients/gemini-cli.json) |
| [Cursor](https://docs.grok.com/build/agents-window/mcp) | [.cursor/mcp.json](clients/cursor.json) |
| [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) | [~/.copilot/mcp-config.json](clients/copilot.json) |
| [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) | [Editor .vscode/mcp.json](clients/vscode.json) or [native Copilot configuration](clients/copilot.json) if your harness uses mcpServers |

Pick one method per client. Merge the GastroSprint entry into your settings and keep other servers. Reconnect and check for `prepare_restaurant_shop` and `preview_international_menu`. If your client restricts tools, add the preview tool to the GastroSprint entry and refresh the tool list. For ChatGPT, see the [separate connection instructions](https://gastrosprint.de/en/pricing/#abholung). Availability depends on your workspace.

### Command line alternatives

**Claude Code**
```sh
claude mcp add --transport http gastrosprint https://app.gastrosprint.de/api/mcp
```

**Codex**
```sh
codex mcp add gastrosprint --url https://app.gastrosprint.de/api/mcp
```

**Gemini CLI**
```sh
gemini mcp add --transport http gastrosprint https://app.gastrosprint.de/api/mcp
```

## For agents and developers

The optional [GastroSprint menu skill](skills/gastrosprint-menu/SKILL.md) helps resolve ambiguous prices and request consent. Copy the entire `gastrosprint-menu` directory into a trusted project's `.agents/skills/` for [Codex](https://developers.openai.com/codex/skills/) or [Gemini CLI](https://geminicli.com/docs/cli/skills/), or `.claude/skills/` for [Claude Code](https://code.claude.com/docs/en/skills). Connect the MCP server separately.

Use `tools/list` to check the available tools and their input schemas. For an international preview, call `preview_international_menu` with the confirmed `country`, `currency`, `menu` and `profile`. Include `profile.region` (empty if unknown) and set `profile.zones` to an empty array. Use integer hundredths of the confirmed currency. Skip image attachments.

For Germany in EUR, use `prepare_restaurant_shop`. Compare the [sample input](examples/menu.md) with the [tool arguments](examples/arguments.json). Prices are integer euro cents. Sizes use full prices, extras use surcharges. The [registry manifest](server.json) describes the hosted service.

## What happens to your data?

Your assistant reads the original file. This endpoint accepts structured menu data and public restaurant details only. Do not send customer records or login details. Drafts expire after one hour. Separate usage metrics can retain a pseudonymous draft reference and timestamps for up to 90 days under normal operation. See [privacy and safe reporting](SECURITY.md).

The MCP tool cannot publish, accept orders, connect printers, process payments or change an existing shop.

[Pricing and installation](https://gastrosprint.de/en/pricing/#abholung) · [Support](https://speisekarte.gastrosprint.de/support) · [Terms](https://gastrosprint.de/agb/)

This repository contains connection files, guidance and examples. GastroSprint operates the hosted service. The application and server implementation remain private.
