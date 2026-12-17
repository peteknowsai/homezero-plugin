# HomeZero Plugin

Connect Claude and Claude Code to your [HomeZero](https://homezero.md) boards and use HomeZero's built-in housing-market research and home-comparison skills.

Published by **PKAI LLC**.

## What is included

### Remote MCP server
Strictly read-only OAuth (`boards:read`) access to the boards in your HomeZero account:
- `list_boards` — list your private home boards, `My home`, `My story`, and saved shared place boards
- `read_board` — inspect a board's tiles, personal brief and study notes, and research freshness
- `read_tile` — read a full tile with its source citations and observation dates
- `search_board` — search tiles and dated local research notebooks for evidence that answers a question

### Skills
- **Boards (`boards`)** — Search and cite your HomeZero place boards, dated research notebooks, private home notes, `My home`, and `My story` with observation dates and direct links.
- **Market research (`market-research`)** — Investigate a town, neighborhood, county, or local housing market using HomeZero evidence standards (parcel vs. ZIP geography, ads vs. unique homes, asking vs. sold prices, observation dates, dated citations, and privacy isolation).
- **Compare homes (`compare-homes`)** — Compare candidate homes or places against your saved `My story` goals, `My home` notes, and dated place research, surfacing concrete gaps to verify next.

## Requirements

- A free [HomeZero](https://homezero.md) account.
- On first use, connect HomeZero through Claude Connectors to sign in and approve read-only access (`boards:read`). Disconnect anytime in [Connected apps](https://homezero.md/oauth/connections).

## Privacy and support

- [Privacy Policy](https://homezero.md/privacy)
- [Terms of Service](https://homezero.md/terms)
- [Support](https://homezero.md/support) (`hello@homezero.md`)
