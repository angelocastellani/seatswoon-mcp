---
name: wedding-seating-chart
description: Use this skill when the user wants to seat wedding or event guests at tables, make a seating chart from a guest list, or keep certain guests together or apart.
---

# Seatswoon

Seatswoon (seatswoon.com) seats a guest list at tables and saves it as a chart the couple keeps editing and prints, with no account.

1. Call `get_seating_chart_options` for limits, styles and prices (optional).
2. Call `make_wedding_seating_chart` with the guest list (`guest_list_text` as pasted, or `guests` with names and households), the table size and count, and `keep_together` / `keep_apart` groups by guest name.
3. Show the seating table by table, say which rules could not be met, and give the private chart link: the couple drags guests there and prints.

Free to make and edit. Printing: Print Pack $14.99 once (the chart poster in 10 styles and 8 sizes, escort cards, place cards and table numbers); Complete $24.99 once (adds welcome sign, QR sign, menus, programs). Each call saves a new chart with the guest names on Seatswoon.

## Use it from an agent

**MCP server (preferred):** `https://seatswoon.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http seatswoon https://seatswoon.com/mcp`.

Tools:
- `make_wedding_seating_chart`: Make a wedding seating chart from a guest list.
- `get_seating_chart_options`: Get seating chart limits, print styles and prices.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://seatswoon.com/agent-api/v1/<tool>`. OpenAPI: https://seatswoon.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://seatswoon.com/agent-api/v1/make_wedding_seating_chart -H 'content-type: application/json' -d '{"guest_list_text":"Emma Johnson & Liam Johnson\nOlivia Brown\nNoah Davis & Ava Davis\nMia Wilson\nLucas Moore\nSophia Taylor\nJames Anderson\nIsabella Thomas","seats_per_table":4,"keep_apart":[["Mia Wilson","Lucas Moore"]],"keep_together":[["Olivia Brown","Sophia Taylor"]],"couple_names":"Emma & Liam"}'
```

Every answer includes links on seatswoon.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
