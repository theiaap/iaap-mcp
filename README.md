# IAAP MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io/) server of the **International Association of Art Photographers (IAAP)**, [theiaap.com](https://theiaap.com/).

It lets an AI assistant (Claude, ChatGPT and any other MCP client) search the photo salons recognised by IAAP, read photographers' records, find certified judges and explain the IAAP honors. A member who signs in can also check their own record, enter salons and the arena, and follow their results. Organisers can run their salons, and judges can follow their seats.

- **Server URL:** `https://theiaap.com/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Sign-in:** OAuth 2.1 with dynamic client registration, on theiaap.com. Public tools work without it.
- **Registry:** `com.theiaap/iaap` in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.theiaap)
- **Guide:** [theiaap.com/connect](https://theiaap.com/connect/), in 30 languages

## Connect

**Claude:** find "International Association of Art Photographers" in the connectors directory, or add a custom connector with the URL `https://theiaap.com/mcp`.

**ChatGPT and other clients:** add a remote MCP server with the URL `https://theiaap.com/mcp`.

**Config file** (clients that take a JSON list of servers):

```json
{
  "mcpServers": {
    "iaap": {
      "type": "http",
      "url": "https://theiaap.com/mcp"
    }
  }
}
```

## Tools (42)

### Public, no sign-in (11)

| Tool | What it does |
|---|---|
| `search_salons` | Photo salons recognised by IAAP, open for entry first: closing date, country, sections, patronages, entry fee |
| `get_salon` | One salon in full: dates, sections, fees, jury, awards, links |
| `search_photographers` | Photographers by name and country |
| `get_photographer` | A photographer's public record: distinctions, IAAP honor and judge level, acceptances and awards |
| `find_judges` | IAAP certified judges, CJ to MJ IAAP |
| `arena_themes` | The arena's weekly themes (blind photo duels) |
| `about_iaap` | How IAAP works: the twelve honors, judges, recognition |
| `search` | Quick search across salons and photographers |
| `fetch` | One salon or photographer in full, by id |
| `verify_certificate` | Checks an IAAP certificate by its number |
| `salon_results` | The published results of a salon |

### Members, after sign-in (17)

| Tool | What it does |
|---|---|
| `my_record` | Own IAAP record and honor progress |
| `my_acceptances` | Own acceptances and awards, newest first |
| `my_salons` | Salons entered, open and recent |
| `my_photos` | Own photos and how each did in salons |
| `my_gallery` | Photos in the gallery on theiaap.com |
| `my_honor_application` | Whether the next IAAP honor can be applied for now |
| `my_entry` | Own entry in one salon |
| `my_results` | Own results in a published salon |
| `my_arena` | Own arena entries, points and duels |
| `check_my_entries` | Checks entries before the jury sees them |
| `plan_my_season` | Salons closing soon that were not entered yet |
| `find_duplicate_photos` | The same photograph kept under two titles |
| `enter_salon` | Enters gallery photos into an open salon (asks first) |
| `update_entry` | Changes an entered photo's title or section (asks first) |
| `withdraw_photo` | Takes a photo out of an open salon (asks first) |
| `enter_arena` | Enters a photo into the arena's weekly theme (asks first) |
| `withdraw_arena_entry` | Takes an arena entry out before its first duel (asks first) |

### Organisers (9)

| Tool | What it does |
|---|---|
| `my_hosted_salons` | The salons the member runs |
| `salon_overview` | A salon at a glance: stage, dates, authors, payments |
| `salon_authors` | Registered authors with their status |
| `set_author_status` | Marks an author paid, or their prints arrived (asks first) |
| `check_salon` | Before judging: the same image in two sections and other problems |
| `match_payments` | Matches bank statement lines to authors |
| `judging_progress` | Every judge's progress |
| `salon_awards` | Minimum points, acceptances and awards per section |
| `set_salon_stage` | Moves the salon to its next stage after closing (asks first) |

### Judges (5)

| Tool | What it does |
|---|---|
| `jury_invitations` | Open invitations to sit on a jury |
| `answer_jury_invitation` | Accepts or declines an invitation (asks first) |
| `my_judging` | Salons the member judges |
| `my_judging_progress` | Own scoring progress in one salon |
| `my_judge_level` | Own judge level and what the next one asks |

Scoring itself stays with the judges on theiaap.com: no tool scores photographs.

## About IAAP

IAAP recognises photographic exhibitions and competitions (salons) at club, national and international level, gives twelve honors from N IAAP to D IAAP for results in those salons, and certifies salon judges. More at [theiaap.com/about](https://theiaap.com/about/).

## Contact

officeiaap@gmail.com · [theiaap.com](https://theiaap.com/)
