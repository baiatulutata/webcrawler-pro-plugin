# WebCrawler Pro signals and scores

How the WebCrawler Pro app scores each page. Use these definitions when explaining a score; they are the tool's heuristics.

## SEO score (0–100, starts at 100, deductions per issue)

Issues come from `pages[].extracted.seo.issues[]` with `sev` = `err` | `warn` | `info`.

| Issue | Severity | Default fix | Pedia |
|---|---|---|---|
| Missing `<title>` | err | Add a unique, descriptive title | https://webcrawler.pro/pedia/seo/title-tags/ |
| Title too short / too long | warn | Aim for 50–60 characters | https://webcrawler.pro/pedia/seo/title-tags/ |
| Missing meta description | err | Write a 140–160 character summary | https://webcrawler.pro/pedia/seo/meta-descriptions/ |
| Meta description too short / long | warn | Aim for 140–160 characters | https://webcrawler.pro/pedia/seo/meta-descriptions/ |
| No H1 | err | One visible H1 that states the topic | https://webcrawler.pro/pedia/seo/h1-headings/ |
| Multiple H1 | warn | Keep one H1, demote the rest | https://webcrawler.pro/pedia/seo/h1-headings/ |
| No canonical | warn | Self-referencing `<link rel="canonical">` | https://webcrawler.pro/pedia/seo/canonicals/ |
| No viewport | warn | `<meta name="viewport" content="width=device-width, initial-scale=1">` | |
| No og:title / og:image | warn | Add Open Graph tags for sharing | |
| Images without alt | warn | Descriptive `alt` on content images, `alt=""` on decorative | https://webcrawler.pro/pedia/seo/image-optimization/ |
| `nosnippet` / low `max-snippet` | warn | Remove, or raise `max-snippet` (answers can't be quoted) | https://webcrawler.pro/pedia/seo/robots-meta/ |
| `data-nosnippet` on the main answer | warn | Remove it from the answer content | https://webcrawler.pro/pedia/seo/robots-meta/ |

Character counts are screening heuristics; Google truncates by pixel width.

Other per-page data: `readability` (wordCount, fleschScore, keyPhrases), `cwv` (lab heuristics: rating, critical, warnings), `imageAudit` (missing dimensions, missing alt, no lazy-load, WebP candidates, LCP candidate), `hreflang` (tags, issues, htmlLang), `schemaValidation` (per-block errors and score).

## AEO score (Answer Engine Optimization, 4 signals × 25 points)

| ID | Signal | Passes when | Fix | Pedia |
|---|---|---|---|---|
| `faq_schema` | FAQPage schema present | A JSON-LD type matches FAQPage or Question | Add FAQPage JSON-LD; each Q&A as Question + acceptedAnswer, matching visible text | https://webcrawler.pro/pedia/aeo/faq-schema/ |
| `question_headings` | H2/H3 phrased as questions | ≥2 H2/H3 end in `?` or start with what/how/why/when/where/who/which/can/does/is/are/do/should/will/would | Rephrase subheadings as the questions users ask | https://webcrawler.pro/pedia/aeo/question-headings/ |
| `entity_clarity` | Clear topic entity in H1 | First H1 has 3–12 words | A specific, concrete H1 naming the thing | https://webcrawler.pro/pedia/aeo/entity-clarity/ |
| `snippet_paragraphs` | Snippet-ready paragraphs | At least one `<p>` of 40–60 words | Under the main heading, a 40–60 word paragraph that directly answers the main question | https://webcrawler.pro/pedia/aeo/snippet-paragraphs/ |

Note: FAQ rich results in Google are limited to authoritative government and health sites. FAQPage markup still helps machines parse Q&A, but never promise a rich result.

## GEO score (Generative Engine Optimization, weights sum to 100)

| ID | Signal | Weight | Passes when | Fix | Pedia |
|---|---|---|---|---|---|
| `author_schema` | Author schema or byline | 20 | Person schema, `"author"` in JSON-LD, or a byline element (`rel=author`, `itemprop=author`, `.author`, `.byline`) | Person schema for the author + visible byline | https://webcrawler.pro/pedia/geo/author-attribution/ |
| `date_published` | datePublished / dateModified | 20 | Either key in any JSON-LD block | Add both to Article/WebPage schema and show the date | https://webcrawler.pro/pedia/geo/dates-freshness/ |
| `org_schema` | Organization schema | 15 | A JSON-LD type of Organization, Brand, Corporation or NewsMedium | Organization JSON-LD with name, url, logo, sameAs | https://webcrawler.pro/pedia/geo/organization-schema/ |
| `factual_density` | ≥1.5 numbers per 100 words | 15 | Body ≥100 words and numeric facts / words ≥ 1.5% | Concrete numbers, measurements, prices, dates | https://webcrawler.pro/pedia/geo/factual-density/ |
| `authority_links` | Links to authoritative sources | 15 | An external link to .gov, .edu, PubMed/NCBI, WHO, World Bank, Reuters, BBC, Nature, ScienceDirect, NIH | Cite at least one primary or authoritative source | https://webcrawler.pro/pedia/geo/authority-links/ |
| `original_research` | Original data signals | 15 | Text like "our study/data/survey", "we found/tested/measured", "case study", "first-hand" | Publish own numbers, tests, case studies | https://webcrawler.pro/pedia/geo/original-research/ |

Site-wide signals (Organization, WebSite) usually belong in the shared layout once; page-level signals (Article, author, dates, FAQ) belong in the page template.

## Reading caveats

- `crawlMode: "dom"` means pages were rendered; `"html"` means server HTML only. JavaScript-injected schema or content may be missing from an HTML-mode crawl: say so before calling it absent.
- `schemaValidation` with "Missing @context" and "Missing @type" on every page while `schemas[].types` is empty usually means a JSON-LD block exists but could not be parsed (invalid JSON, templating left in, or an empty script tag). Ask the user to check the page source.
- Low word counts on product or category pages often mean the content is in elements the extractor does not count; check one page before calling the whole site thin.
- Response times are measured from the WebCrawler Pro proxy, not real users. They are not Core Web Vitals field data.

## Learn more

- Pedia hub: https://webcrawler.pro/pedia/
- SEO vs AEO vs GEO: https://webcrawler.pro/pedia/overview/three-pillars/
- Recommended workflow: https://webcrawler.pro/pedia/overview/workflow/
- Measuring SEO, AEO and GEO: https://webcrawler.pro/pedia/overview/measurement-kpis/
