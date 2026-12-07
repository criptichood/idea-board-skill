# Idea Board Agent Skill

Official standalone agent skill for connecting AI coding assistants (Antigravity, Claude Code, Cursor, Codex, Windsurf, Gemini CLI, OpenCode) to [Idea Board](https://ideas.criptichood.com) via MCP.

## Install

```bash
npx skills add criptichood/idea-board-skill
```

## What This Skill Teaches Your Agent

- **Zero-waste board discovery:** Uses `search_boards`, `current_board`, and `get_next_step` instead of dumping entire boards.
- **Single-call batching:** Creates up to 25 cards (with optional curated paper `color` tokens) and wires their arrows in one `add_pins_bulk` request (or `connect_pins_bulk` for existing cards).
- **Local & generated image uploads:** Walks the agent through `create_image_upload_url` → HTTP `PUT` → attaching the board-scoped `objectKey`.
- **Safe board memory & sharing:** Prevents accidentally pinning to the wrong board and uses `get_share_link` for collaborator vs. read-only links.

## Prerequisites

1. Generate an MCP token at **Idea Board → Agents & AI** (`/agents`).
2. Add the `idea-board` MCP server config to your coding agent.

## Repository Structure

```text
idea-board-skill/
├── README.md
└── skills/
    └── idea-board/
        └── SKILL.md
```
