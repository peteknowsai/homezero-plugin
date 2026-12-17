---
name: compare-homes
description: Compare candidate homes or places against a member's personal moving goals, tour notes, and current home in HomeZero. Use when the user asks how a home fits My story, wants a side-by-side comparison of saved homes or towns, wants tour-prep questions, or is weighing staying, selling, waiting, or moving.
---

# Compare homes and places against My story and My home

Help the member make a decision they can explain by combining their own private goals and observations with dated local evidence from their HomeZero boards.

## Workflow

1. **Gather the member's context and candidate boards.**
   - Call the HomeZero MCP server's `list_boards` tool to locate `My story` (`kind: "my-story"`), `My home` (`kind: "my-home"`), relevant private home boards (`kind: "home"`), and the parent shared place boards (`kind: "place"`).
   - If the HomeZero MCP tools are missing or ask for sign-in, tell the user to connect HomeZero first (for example, run `/mcp` in Claude Code or connect HomeZero in Connectors) rather than guessing their saved notes or goals.
   - Call the HomeZero server's `read_board` tool on `My story` and `My home` (when present) to read what the member actually prioritized: roles, constraints, budget, timeline, and open concerns.
   - Call `read_board` and `read_tile` on each candidate home board and `search_board` on its parent place board for neighborhood, tax, school, or market context.
2. **Separate three kinds of information clearly.**
   - **Your goals and notes:** What the member wrote in `My story`, `My home`, or private home boards (quote or summarize faithfully without extrapolating).
   - **Dated evidence:** Verified tiles and research pages from place or property boards, always paired with their observation dates and `homezero.md` links.
   - **Gaps to verify:** Missing inspection details, unverified boundaries, unknown carrying costs, or open questions that could change the decision.
3. **Build a decision-focused comparison.**
   - Score or compare each candidate directly against the member's stated criteria from `My story` (not a generic checklist).
   - Highlight tradeoffs plainly (for example, location vs. condition, price ceiling vs. property taxes/upkeep, staying vs. moving).
   - Never invent property attributes, inspection outcomes, or market availability that are not in the boards.
4. **End with concrete next checks.**
   - Propose 2 to 4 specific questions worth checking on the next tour, in county/parcel records, or with an inspector or local resident — focusing on unknowns that would actually change the choice.
   - Keep all private notes, addresses, and `My story` details confined to this private conversation. Never suggest copying private details onto a shared place board.
