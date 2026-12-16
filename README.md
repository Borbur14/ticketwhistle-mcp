# TicketWhistle: football ticket sale alerts

TicketWhistle tells you when football tickets go on sale. It covers 300+ clubs worldwide and reads every sale date from the club's official website. It can also send a free email alert before a sale opens.

It runs as a hosted service on ticketwhistle.com. There is no sign-in and no API key.

TicketWhistle never sells tickets. Every sale it lists points to the club's official ticket page, where fans buy.

## Docs and support

TicketWhistle is also in the Claude connectors directory. Docs and support are at https://ticketwhistle.com/en/legal/developers.html.

## Claude plugin

This repository is also a Claude plugin. It holds the TicketWhistle tools and a football ticket finder skill. The skill tells Claude how to answer ticket questions: the club's local time, who can buy in each phase, the official source, and when to offer an alert.

Example questions: "When do Real Madrid tickets go on sale?" or "Which Premier League ticket sales open this week?"

## Tools (5)

| Tool | What it does |
|---|---|
| `upcoming_ticket_sales` | Upcoming sale openings (members' sales, ballots, general sale) across the covered clubs and competitions, with the official source |
| `get_club_ticket_windows` | Sale windows for one club, with the club's local time zone and the official source |
| `ticket_release_stats` | How much notice clubs give and what time sales usually open |
| `list_clubs` | The clubs covered (LaLiga, Premier League, Serie A, Ligue 1, Bundesliga, Segunda División, Championship, Primeira Liga, Eredivisie, Süper Lig, MLS, Liga MX, Brasileirão, Argentina and more) |
| `create_ticket_alert` | Signs a fan up for email alerts, only when they ask and give their own email. Nothing is sent until the fan clicks the confirmation email |

All tools except `create_ticket_alert` are read-only. Alerts are free for one club. An optional yearly plan adds more clubs and reminders.

## Contact

hola@ticketwhistle.com. Ithela FZ LLC, FCC, UAE. Privacy: https://ticketwhistle.com/en/legal/privacy.html

## Licence

Documentation in this repository: MIT.
