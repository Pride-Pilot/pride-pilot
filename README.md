# Pride Pilot

Travel answers for LGBTQ+ travelers, inside the AI assistant you already use.

Pride Pilot is a remote MCP server that gives AI assistants dated, sourced information for gay, lesbian, bisexual, trans, nonbinary and queer travelers: laws and public acceptance, trans and nonbinary ID and entry, official travel advice, Pride and LGBTQ+ events, verified bars and neighborhoods, welcoming stays, tours, and who to call for help. It covers 227 countries and territories and 18 LGBTQ+ hub cities. It's free, with no account or sign-in.

**Server address:** `https://mcp.pridepilot.app/mcp` (Streamable HTTP, no authentication)

**Website:** [pridepilot.app](https://pridepilot.app)

## Connect

**Claude:** add Pride Pilot from the [Claude directory](https://claude.ai/directory/pride-pilot), or add `https://mcp.pridepilot.app/mcp` as a custom connector.

**Claude Code:**

```bash
claude mcp add --transport http pride-pilot https://mcp.pridepilot.app/mcp
```

**ChatGPT:** on paid plans, add `https://mcp.pridepilot.app/mcp` as a custom connector.

**Other assistants and agent tools:** any client that supports remote MCP servers over Streamable HTTP can connect with the same address.

Full steps for each assistant are on [pridepilot.app](https://pridepilot.app/#connect).

## Tools

| Tool | What it does |
|---|---|
| `plan_lgbtq_trip` | Plans one destination in a single call: travel conditions, events on the trip dates, verified places, welcoming stays and tours. |
| `check_destination_safety` | Dated, sourced conditions broken into separate dimensions: legal protections, public acceptance and showing affection, trans and nonbinary ID and entry, official advisories and recent changes, help on the ground, and entry and health. |
| `find_lgbtq_events` | Pride and LGBTQ+ events between two dates. Events with dates confirmed by an organizer, tourism board or ticket listing are kept apart from events whose dates aren't confirmed yet. |
| `find_lgbtq_places` | Gay and lesbian bars, queer clubs, drag venues, beaches, neighborhoods, community centers and more that Pride Pilot has verified, each with how it was vetted. |
| `find_welcoming_stays` | Stays Pride Pilot has vetted, plus hotel searches on booking sites with their own LGBTQ+ welcoming filter switched on. |
| `find_lgbtq_tours` | Queer-led and LGBTQ+ focused tours Pride Pilot has checked, plus general bookable tours that it hasn't reviewed. |
| `get_help` | Who to call when something goes wrong on a trip: local emergency numbers where verified, LGBTQ+ helplines, and the 24/7 lines the US, UK and Canadian governments run for their citizens abroad. |

All tools are read-only.

## What you can ask

- "Can my girlfriend and I hold hands in Marrakech?"
- "I'm trans and my passport has an X marker. What should I know before flying to Dubai?"
- "Are there any Pride events in Spain in June?"
- "Plan a week in Puerto Vallarta for my husband and me in February."
- "Someone stole my passport in Bangkok. Who do I call?"

## How answers are labeled

- **No single safe or unsafe score.** A place can be fine on one dimension and risky on another, and for one kind of traveler but not another, so each dimension is shown on its own.
- **Every item is dated and sourced,** with advice on what to confirm before you go.
- **Vetted and general results are kept apart.** Only places Pride Pilot has checked appear as vetted, with how each was checked (LGBTQ+ owned, IGLTA member, reviewer check, press). General booking results are labeled as not reviewed.
- **Unconfirmed event dates are labeled as unconfirmed.**

## Coverage

227 countries and territories, plus 18 LGBTQ+ hub cities with verified places and events: Amsterdam, Bangkok, Berlin, Fort Lauderdale, Gran Canaria, Lisbon, London, Madrid, Mexico City, Mykonos, New York City, Palm Springs, Paris, Provincetown, Puerto Vallarta, Rio de Janeiro, São Paulo and Sitges.

Sources include official UK and US government travel advice, tourism boards, event organizers, human rights organizations and LGBTQ+ business directories. Conditions are reviewed every week.

## Privacy

No accounts, and nothing about who is traveling is stored. Logs carry only the tool, the destination and the assistant's short name. See the [privacy policy](https://pridepilot.app/privacy).

## Affiliate links

Some hotel and tour results include affiliate links, which are labeled. Pride Pilot may earn a commission if you book through one. Nobody pays to be included.

## Listings

- [Claude directory](https://claude.ai/directory/pride-pilot)
- Official MCP Registry: `app.pridepilot/pride-pilot`
- [Glama](https://glama.ai/mcp/connectors/app.pridepilot/pride-pilot)

## About this repository

This repository holds Pride Pilot's public listing information. The server runs at the address above; its code and data aren't published here.

## Contact

Questions, corrections or a place to report: [hello@pridepilot.app](mailto:hello@pridepilot.app) · [Support](https://pridepilot.app/support) · [Terms](https://pridepilot.app/terms)

Conditions change. Confirm anything time sensitive with official sources before you go.
