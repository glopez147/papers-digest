# papers-digest

Anchor repo for a Claude Code routine that emails a daily digest of new
scientific papers in computational biochemistry / biocatalysis / MD /
AI-for-proteins / AI-for-small-molecules.

The routine itself lives at
[claude.ai/code/routines](https://claude.ai/code/routines). This repo
only holds the prompt and the MCP server declaration so they are
versionable and editable.

## Layout

```
.mcp.json               # paper-search-mcp via uvx (arXiv/PubMed/bioRxiv/medRxiv)
CLAUDE.md               # routine context
prompts/
  daily-digest.md       # the prompt the routine runs
```

## How the daily run works

1. Schedule trigger fires (daily, 09:00 local time).
2. Claude Code clones this repo, reads `CLAUDE.md`, and loads `paper-search-mcp`.
3. It runs `prompts/daily-digest.md`: searches the four sources for the
   last 72h, ranks, filters, and emails the digest via the Gmail connector.
4. No commits or branches are pushed. The repo is read-only from the
   routine's perspective.

## Editing the digest

- **Prompt changes**: edit `prompts/daily-digest.md` and push. The next
  run picks it up automatically.
- **MCP changes**: edit `.mcp.json` and push. The cloud environment cache
  may need a rebuild — bump the setup script or wait ~7 days.
- **Schedule / connectors / network**: edit the routine on
  [claude.ai/code/routines](https://claude.ai/code/routines).

## Local sanity check

To verify the MCP server boots:

```bash
uvx paper-search-mcp --help
```

To verify the prompt renders, open `prompts/daily-digest.md`.
