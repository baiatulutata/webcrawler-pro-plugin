# WebCrawler Pro plugin for AI assistants

Turn a real [WebCrawler Pro](https://webcrawler.pro/) crawl into SEO, AEO and GEO fixes inside Claude Code, Claude, Cursor or Codex.

Most SEO skills work from whatever you paste. This one reads the actual crawl: every page's titles, canonicals, schema, AEO and GEO signal results, so answers come with counts and example URLs instead of generic checklists.

## Skills

| Skill | Use it for |
|---|---|
| `webcrawler` | Start here. Loads a scan (share link, scan ID or export), builds a digest and routes to the right workflow. |
| `webcrawler-site-audit` | Technical and on-page SEO: indexability, canonicals, duplicates, thin pages, schema, hreflang, images. |
| `webcrawler-aeo-geo` | Why AEO/GEO scores are low and the exact JSON-LD, headings and answer paragraphs to add, per template. |
| `webcrawler-fix-plan` | A ranked plan and developer-ready tickets with acceptance criteria. |
| `webcrawler-llms-txt` | A spec-compliant llms.txt built from the crawled pages. |

## Quick start

1. Crawl your site at https://webcrawler.pro/app/ (free, no signup for small sites).
2. Click **💾 Save**, then **Copy link**, e.g. `https://webcrawler.pro/app/?scan=b01b0131-20260717-091344`.
3. Ask your assistant: *"Audit this WebCrawler scan and tell me what to fix first: <link>"*.

## Install

### Claude Code

```bash
/plugin marketplace add baiatulutata/webcrawler-pro-plugin
/plugin install webcrawler-pro@webcrawler-pro
```

### Cursor

Copy the five folders from `plugins/webcrawler-pro/skills/` into `~/.cursor/skills/` (all projects) or `<project>/.cursor/skills/` (one project). Restart Cursor.

### Codex

Copy the same folders into `~/.codex/skills/`.

### Claude (web and desktop)

Settings → Capabilities → Plugins → Upload, and choose the plugin zip from https://webcrawler.pro/ai-plugins/ (`webcrawler-plugin.zip`). That archive has `.claude-plugin/plugin.json` one folder down, which is what Claude checks. The GitHub repository is a marketplace (for Claude Code) and will fail that check.

## Requirements

- Python 3 (standard library only) for the bundled `scan_summary.py`. Without Python the skills fall back to reading the scan JSON directly.
- Network access to `webcrawler.pro` when you pass a link or ID. Local exports work offline.

## More

- Product: https://webcrawler.pro/
- Plugin page: https://webcrawler.pro/ai-plugins/
- Chrome extension: https://webcrawler.pro/chrome-extension/
- Pedia (SEO, AEO, GEO guides): https://webcrawler.pro/pedia/
- Support: hello@webcrawler.pro
