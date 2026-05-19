# Routine context — daily papers digest

This repo is the anchor for a scheduled Claude Code routine that emails a
daily literature digest. You are running as that routine.

## What to do

Execute the prompt in `prompts/daily-digest.md`. That file is the single
source of truth for the digest's areas, sources, filters, ranking, and
output format. Do not deviate from it.

## Tools available

- **`paper-search-mcp`** (declared in `.mcp.json`): search arXiv, PubMed,
  bioRxiv, medRxiv. Prefer this over web scraping for those four sources.
- **WebFetch / WebSearch**: use only for **chemRxiv**, which the MCP
  doesn't cover. Hit
  `https://chemrxiv.org/engage/chemrxiv/search-dashboard` with the area
  keywords and a 72h date filter.
- **Gmail connector** (configured on the routine, not in this repo): the
  only delivery channel. Send the digest as HTML to
  `gonzalomlp147@gmail.com`.

## Hard rules

- Do **not** push to the repo. Do not create branches, commits, or PRs.
- Do **not** write files outside of `/tmp`. The digest is delivered by
  email; no artifacts need to be saved.
- If a source fails, continue with the others and note it at the end of
  the email body.
- If zero papers pass the filter, still send a short email so the user
  knows the run completed.
- Today's date comes from `date -u +%Y-%m-%d`. Do not assume.

## Style

- Output language: Spanish (Argentina), same as the prompt.
- Email subject format: `Papers del día — DD MMM YYYY` (e.g. `19 May 2026`).
- Be terse in the one-liner per paper (25–40 words).
