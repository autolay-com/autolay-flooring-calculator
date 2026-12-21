# Autolay flooring calculator

Flooring calculator and floor layout planner for the Gemini command line tool. It connects the assistant to the Autolay connector at `https://www.autolay.com/mcp`, a remote Model Context Protocol server. This repository holds only the description file; nothing is installed or run on your computer besides the connection.

## What it does

Autolay lays laminate, parquet, vinyl, carpet or tiles into a room with the real product sizes and its own layout engine. It returns the floor area, the waste in percent, the full and cut pieces and the packs to buy, plus a picture and a link that opens the full laying plan on autolay.com.

Plan one room or a whole job of up to 12 rooms, compare patterns such as straight, brick, herringbone and chevron, and change a plan without starting over. Get the cut list as CSV and printable PDF, cost ranges for material and laying in seven countries, and the extras: underlay, skirting board, grout, tile adhesive, levelling compound and primer.

Rooms are given as width and length or as the corners of any shape, in metres or in feet and inches. No account and no key are needed. Requests are limited per hour.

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
2. Plan 60 by 60 centimetre tiles in an L-shaped room with corners 0,0 5,0 5,3 3,3 3,6 0,6, and tell me the grout and adhesive I need.
3. Compare straight, herringbone and chevron parquet in a 16 by 13 foot room and give me the cut list as a PDF.
4. Plan the kitchen, hall and two bedrooms with the same vinyl and estimate the cost in Germany.

## Tools

| Tool | What it does |
|---|---|
| `list_materials` | Lists the floor coverings that can be planned (tile, laminate, parquet, vinyl, carpet) with piece sizes and pack contents. |
| `plan_floor` | Lays a chosen floor covering in one room and returns the quantities, a picture and the plan link. |
| `plan_rooms` | Plans 2 to 12 rooms of one job in one go and returns one shopping list. |
| `change_plan` | Changes an existing plan (product, pattern, room, start point) without starting over. |
| `compare_patterns` | Compares laying patterns such as straight, brick, herringbone and chevron by waste and packs. |
| `get_result` | Reads a plan by its token, for example one that was still being calculated. |
| `plan_details` | Lists the rows in laying order, the full pieces and the cut pieces grouped by size. |
| `cut_list` | Returns the cut list as CSV and as a printable PDF. |
| `estimate_cost` | Gives cost ranges for material and laying in seven countries. |
| `accessories` | Counts underlay, vapour barrier, seam tape and skirting board. |
| `tile_materials` | Works out grout and tile adhesive in kilograms and bags. |
| `floor_preparation` | Works out levelling compound, primer and screed for the subfloor. |

## Links

- Documentation: https://www.autolay.com/developers
- Support: https://www.autolay.com/en/support
- Privacy policy: https://www.autolay.com/en/privacy-policy
- Terms: https://www.autolay.com/en/terms

The calculation runs on the servers of Autolay GmbH. The room dimensions and the chosen product are sent there; the privacy policy says what is kept and for how long.

Copyright (c) 2026 Autolay GmbH.
