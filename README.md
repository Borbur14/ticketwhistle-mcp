# TicketWhistle: football ticket sale alerts (remote MCP server)

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=ticketwhistle&config=eyJ1cmwiOiJodHRwczovL3RpY2tldHdoaXN0bGUuY29tL21jcCJ9)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=ticketwhistle&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fticketwhistle.com%2Fmcp%22%7D)

Answers "when do tickets go on sale?" for 300+ football clubs worldwide, and sets up free email alerts before official ticket sales open. Served as a **remote MCP server**: no sign-in, no API key.

- **Endpoint:** `https://ticketwhistle.com/mcp` (Streamable HTTP)
- **Docs, REST API and support:** https://ticketwhistle.com/en/legal/developers.html
- **OpenAPI:** https://ticketwhistle.com/openapi.json
- **Official MCP Registry:** `com.ticketwhistle/ticketwhistle`
- **Website:** https://ticketwhistle.com (8 languages)

TicketWhistle is an alert service. It never sells tickets: every sale it lists links the club's official ticket page, where fans buy. Sale dates are read from the clubs' official websites.

This repository holds the documentation and client set-up for the hosted server. The server runs on ticketwhistle.com; nothing needs to be installed.

## Connect

**Claude:** TicketWhistle is in the Claude connectors directory. Or add it by hand: Settings → Connectors → Add custom connector → `https://ticketwhistle.com/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http ticketwhistle https://ticketwhistle.com/mcp
```

**Cursor / VS Code / any client that reads `mcp.json`:**

```json
{
  "mcpServers": {
    "ticketwhistle": {
      "url": "https://ticketwhistle.com/mcp"
    }
  }
}
```

Example questions: *"When do Real Madrid tickets go on sale?"*, *"Which Premier League ticket sales open this week?"*

## Claude plugin (connector + skill)

This repository is also a Claude plugin: the remote connector above plus a "football ticket finder" skill that tells Claude how to answer ticket questions (local time, who can buy in each phase, official links) and when to offer an alert.

Claude Code:

```bash
/plugin install ticketwhistle --marketplace Borbur14/ticketwhistle-mcp
```

## Tools (4)

| Tool | What it does |
|---|---|
| `upcoming_ticket_sales` | Upcoming ticket sale openings (members' sales, ballots, general sale) across the covered clubs and competitions, with the official source link |
| `get_club_ticket_windows` | Ticket sale windows for one club, with the club's local time zone and the official source |
| `list_clubs` | The clubs covered (LaLiga, Premier League, Serie A, Ligue 1, Bundesliga, Segunda División, Championship, Primeira Liga, Eredivisie, Süper Lig, MLS, Liga MX, Brasileirão, Argentina and more) |
| `create_ticket_alert` | Signs a fan up for email alerts, only when they ask and give their own email. Double opt-in: nothing is sent until the fan clicks the confirmation email |

The first three are read-only. Alerts are free for one club; an optional yearly subscription adds more clubs and reminders (see the website).

## Listed in

- Claude connectors directory
- Official MCP Registry: `com.ticketwhistle/ticketwhistle`
- Glama: https://glama.ai/mcp/connectors/com.ticketwhistle/ticketwhistle
- mcpservers.org

## Contact

hola@ticketwhistle.com · Ithela FZ LLC, FCC, UAE · Privacy: https://ticketwhistle.com/en/legal/privacy.html

## Licence

Documentation in this repository: MIT. Made by fans, for fans.
