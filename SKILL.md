---
name: sn-docs-harvester
description: >-
  Download official ServiceNow documentation from servicenow.com/docs as local
  markdown files using the FluidTopics khub API. Use when the user needs to fetch,
  update, refresh, or expand ServiceNow reference docs for any project. Also use
  when the user mentions missing ServiceNow docs, wants to pull docs for a specific
  ServiceNow API or product area (Flow Designer, Integration Hub, CMDB, ATF, CICD,
  etc.), or says things like "download the SN docs for X", "get the latest ServiceNow
  docs", "harvest docs from servicenow.com", or "update the local docs".
---

# ServiceNow Documentation Harvester

Downloads official documentation from servicenow.com/docs via the FluidTopics
khub API. **No authentication required.** Works from plain Python on any surface.

## Prerequisites

- Python 3 (stdlib only — no pip installs required)
- Optional: `pip install html2text` for better markdown conversion
- **claude.ai:** `www.servicenow.com` must be in proxy allowed domains

## API Reference

**Base URL:** `https://www.servicenow.com/docs/api/khub`

The path starts with `/docs`: `/api/khub/` without it returns 403.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/docs/api/khub/clustered-search` | Search (body: `{"query":"..."}`) |
| GET | `/docs/api/khub/maps/{mapId}/pages` | TOC (recursive page tree) |
| GET | `/docs/api/khub/maps/{mapId}/topics/{id}/content` | Topic HTML |
| GET | `/docs/api/khub/maps/{mapId}` | Map metadata |
| GET | `/docs/api/khub/locales` | Available languages |

## Usage

```bash
# Search and list maps
python3 scripts/harvest.py --search "CMDB health" --list

# Harvest the top search hit's topic and its children (not its whole map);
# --subtree overrides, and must be in the top hit's map
python3 scripts/harvest.py --search "CICD API" -o cicd-api.md -v

# Harvest entire map
python3 scripts/harvest.py --map-id MAP_ID -o output.md -v

# Harvest specific section (recommended for large maps)
python3 scripts/harvest.py --map-id MAP_ID --subtree CONTENT_ID -o output.md -v

# Show TOC tree
python3 scripts/harvest.py --map-id MAP_ID --show-toc

# Other locales (default en-US; "all" disables the filter)
python3 scripts/harvest.py --search "Fluent API" --list --lang ja-JP

# Large single-page topics (e.g. CICD API): raise the 30 s request timeout
python3 scripts/harvest.py --map-id MAP_ID --subtree CONTENT_ID -o cicd.md --timeout 180
```

> **Locale pitfall:** every map exists in six locales (en-US, fr-FR, de-DE, ja-JP,
> ko-KR, pt-BR), and non-English maps often keep English titles. Search is filtered
> to `--lang`; prefer explicit en-US `--map-id` values from `references/known-maps.md`.
> The script warns on stderr if a `--map-id` is in another locale.

## Known Maps

See `references/known-maps.md` for verified mapIds and subtree contentIds.

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| 403 | Wrong path `/api/khub/` | Use `/docs/api/khub/` |
| 404 on search | Search is POST | POST to `/docs/api/khub/clustered-search` |
| Blocked in claude.ai | Domain not in proxy | Add `www.servicenow.com` |
| Output in French/Japanese/... | Non-en-US map (English title) | Use `--lang en-US` (default) or an en-US mapId |
| Timeout on one big topic | 30 s default | `--timeout 180` |
