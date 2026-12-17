# HomeZero Plugin

Connect Claude and Claude Code to your [HomeZero](https://homezero.md) boards (`https://homezero.md/mcp`) and give your agents HomeZero's built-in housing-market research and home-comparison skills.

Published by **PKAI LLC**.

## What is included

### Remote MCP server (`https://homezero.md/mcp`)
Strictly read-only OAuth (`boards:read`) access to the boards in your HomeZero account:
- `list_boards` — list your private home boards, `My home`, `My story`, and saved shared place boards
- `read_board` — inspect a board's tiles, personal brief/study notes, and research freshness
- `read_tile` — read a full tile with its source citations and observation dates
- `search_board` — search tiles and dated local research notebooks for evidence that answers a question

### Skills
- **`/homezero:boards`** — Search and cite your HomeZero place boards, dated research notebooks, private home notes, `My home` and `My story` with observation dates and direct links.
- **`/homezero:market-research`** — Investigate a town, neighborhood, county or local housing market using HomeZero evidence standards (parcel vs. ZIP geography, ads vs. unique homes, asking vs. sold prices, observation dates, dated citations, and privacy isolation).
- **`/homezero:compare-homes`** — Compare candidate homes or places against your saved `My story` goals, `My home` notes, and dated place research, surfacing concrete gaps to verify next.

## Install in Claude Code

Install in one step in Claude Code 2.1.275+:

```text
/plugin install homezero --marketplace peteknowsai/homezero-plugin
```

Or add the marketplace and install in two steps:

```text
/plugin marketplace add peteknowsai/homezero-plugin
/plugin install homezero@homezero-plugin
```

You can also run it directly from a local checkout:

```sh
claude --plugin-dir .
```

## Requirements

- A free HomeZero account at [https://homezero.md](https://homezero.md).
- On first use, run `/mcp` (or connect HomeZero in Claude Connectors) to complete OAuth sign-in on `homezero.md` and approve read-only access (`boards:read`). Disconnect anytime at [https://homezero.md/oauth/connections](https://homezero.md/oauth/connections).

## Privacy and support

- Privacy Policy: [https://homezero.md/privacy](https://homezero.md/privacy)
- Terms of Service: [https://homezero.md/terms](https://homezero.md/terms)
- Support: [https://homezero.md/support](https://homezero.md/support) (`hello@homezero.md`)
