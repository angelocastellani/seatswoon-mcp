# Seatswoon MCP server

Wedding seating charts: seat a guest list at tables with keep-together and keep-apart rules.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://seatswoon.com/mcp`. Official MCP Registry name: `com.seatswoon/seatswoon`. Docs: https://seatswoon.com/agents

## Tools

- `make_wedding_seating_chart`: Use this when someone wants their wedding (or party) guests seated at tables: pass the guest list as pasted text or as names with households, the table size and count, and groups to keep together or apart. Seats them with Seatswoon's auto-seat (households and keep-together groups at one table, keep-apart pairs at different tables), saves the chart on Seatswoon (guest names are stored there under a private link) and returns the seats table by table, guests left without a seat, rules it could not meet, and the chart's private link where the couple edits and prints. Each call saves a new chart. Free; printing is $14.99 (Print Pack) or $24.99 (Complete) once, on the chart page. Do not use for RSVPs or venue booking. Up to 600 guests.
- `get_seating_chart_options`: Use this when someone asks what Seatswoon can do before making a chart: how many guests and tables it handles, table shapes, the 10 print styles and 8 poster sizes, every printed piece with its size, and the prices (free to make; Print Pack $14.99, Complete $24.99, upgrade $10.00, all once per chart). Do not use to seat guests: use make_wedding_seating_chart. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://seatswoon.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http seatswoon https://seatswoon.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/seatswoon-mcp` then `/plugin install seatswoon@seatswoon-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/seatswoon-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=seatswoon&config=eyJ1cmwiOiJodHRwczovL3NlYXRzd29vbi5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522seatswoon%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fseatswoon.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://seatswoon.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/seatswoon-mcp` (skill `wedding-seating-chart`)
- **No MCP?** POST JSON to `https://seatswoon.com/agent-api/v1/<tool>` ([OpenAPI](https://seatswoon.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://seatswoon.com/privacy · Support: hello@seatswoon.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://seatswoon.com.
