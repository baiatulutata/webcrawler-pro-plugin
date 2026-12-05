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
# from the unzipped download (or a git clone of this repo)
/plugin marketplace add ./webcrawler-plugin
/plugin install webcrawler-pro@webcrawler-pro
```

### Cursor

Copy the five folders from `plugins/webcrawler-pro/skills/` into `~/.cursor/skills/` (all projects) or `<project>/.cursor/skills/` (one project). Restart Cursor.

### Codex

Copy the same folders into `~/.codex/skills/`.

### Claude (web and desktop)

Settings → Capabilities → Skills → Upload skill. Upload each folder from `skills/` as a zip (start with `webcrawler`).

## Requirements

- Python 3 (standard library only) for the bundled `scan_summary.py`. Without Python the skills fall back to reading the scan JSON directly.
- Network access to `webcrawler.pro` when you pass a link or ID. Local exports work offline.

## More

- Product: https://webcrawler.pro/
- Plugin page: https://webcrawler.pro/ai-plugins/
- Chrome extension: https://webcrawler.pro/chrome-extension/
- Pedia (SEO, AEO, GEO guides): https://webcrawler.pro/pedia/
- Support: hello@webcrawler.pro
