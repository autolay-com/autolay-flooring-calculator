# Autolay flooring calculator

An extension for the Gemini command line tool. It connects the assistant to the Autolay flooring calculator at `https://www.autolay.com/mcp`, a remote Model Context Protocol server. This repository holds only the description file; nothing is installed or run on your computer besides the connection.

## What it does

Give the assistant a room and a floor covering. The calculator lays the real pieces in the room and returns:

- the floor area,
- the waste in percent,
- the number of full and cut pieces,
- the packs to buy,
- a link that opens the full layout plan on autolay.com to view, edit or print.

The room is given as width and length in metres, or as the corners of any shape. The floor covering is chosen from the built-in list of laminate, parquet, vinyl and tile products, together with a laying pattern.

No account and no key are needed. Requests are limited per hour.

## Install

```
gemini extensions install https://github.com/autolay-com/autolay-flooring-calculator
```

Restart the Gemini command line tool afterwards. To remove it: `gemini extensions uninstall autolay-flooring-calculator`.

Without the extension, the same connector can be added by hand to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "autolay": {
      "httpUrl": "https://www.autolay.com/mcp"
    }
  }
}
```

## Example prompts

1. How many packs of 1.38 by 0.19 metre laminate do I need for a 4.2 by 3.6 metre room, and how much waste?
2. Plan 60 by 60 centimetre tiles in an L-shaped room with corners 0,0 5,0 5,3 3,3 3,6 0,6.
3. Which parquet products can you plan, and which pattern wastes least in a 5 by 4 metre room?

## Tools

| Tool | What it does |
|---|---|
| `list_materials` | Lists the floor coverings that can be planned, with an optional search word. |
| `plan_floor` | Lays a chosen floor covering in a room and returns the quantities and the plan link. |
| `get_result` | Fetches the result of a plan that was still being calculated. |

## Links

- Documentation: https://www.autolay.com/developers
- Support: https://www.autolay.com/en/support
- Privacy policy: https://www.autolay.com/en/privacy-policy
- Terms: https://www.autolay.com/en/terms

The calculation runs on the servers of Autolay GmbH. The room dimensions and the chosen product are sent there; the privacy policy says what is kept and for how long.

Copyright (c) 2026 Autolay GmbH.
