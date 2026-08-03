# KeywordSaver.com — SEO & GEO Optimization Plan
*Rebuilt as a static HTML site · Keyword data from DataForSEO (Google Ads volume + Labs keyword difficulty, US, pulled 2026-08-03)*

## 1. Why static HTML

The previous site was a Vite/React single-page app: crawlers and AI assistants fetching raw HTML got only a meta title (verified — WebFetch of the old homepage returned nothing but the `<title>` tag). Every page now ships complete, semantic HTML with content, schema, and internal links visible on first byte. No JS is required to render anything; the only scripts are analytics.

## 2. Keyword landscape (DataForSEO)

| Keyword | US vol/mo | KD | Target page |
|---|---|---|---|
| etsy seo | 2,900 | 22 | /blog/how-to-do-etsy-seo (supporting: whole cluster) |
| **etsy seo tool** | **2,900** | **2** | **/etsy-seo-tool** (biggest prize: high volume, trivial difficulty) |
| etsy tags | 880 | 3 | /blog/etsy-tags-explained |
| etsy tag generator | 390 | – | *(gap — see §6)* |
| etsy keyword tool | 320 | 3 | /etsy-seo-tool (secondary) |
| etsy keyword research tool | 260 | 1 | /etsy-seo-tool (secondary) |
| etsy seo tips | 260 | 7 | blog cluster |
| etsy keywords / etsy keyword research | 140 ea | 9 | /blog/how-to-find-keywords-for-etsy |
| free etsy seo tool | 110 | 1 | / (homepage) |
| etsy title generator | 110 | – | *(gap — see §6)* |
| etsy listing optimization | 90 | 16 | blog cluster |
| etsy algorithm | 70 | 5 | /blog/how-etsy-search-works |
| free etsy keyword tool / etsy keyword tool free | 70 ea | 2–5 | /free-etsy-seo-tool |
| best etsy seo tool | 70 | – | /best-free-etsy-seo-tools |
| erank / everbee / marmalead / sale samurai (brand) | 18k / 15k / 1.3k / 1.3k | – | alternative pages ride these via "X alternative" |
| everbee alternative | 30 | – | /everbee-alternative |
| erank alternative | 20 | – | /erank-alternative |
| marmalead / sale samurai alternative | 10 ea | – | respective pages |

**Read on the data:** every commercial keyword in this niche is low-difficulty (KD ≤ 22). The head terms "etsy seo tool" and "etsy seo" carry ~25× the volume of "free etsy seo tool" — the cluster's job is to rank /etsy-seo-tool for the head term while the homepage owns the "free" variant. Competitor "alternative" queries are tiny in Google but heavily asked to AI assistants, which is why each competitor gets a dedicated, citable page (GEO play, not a volume play).

## 3. Keyword-to-page map (one primary keyword per page — no cannibalization)

| Page | Primary | Intent |
|---|---|---|
| `/` | free etsy seo tool | Transactional — the product |
| `/etsy-seo-tool` | etsy seo tool | Category explainer (does not lead with "free") |
| `/free-etsy-seo-tool` | free etsy keyword tool | Comparison — "is anything actually free" |
| `/erank-alternative` | erank alternative | Competitor comparison |
| `/marmalead-alternative` | marmalead alternative | Competitor comparison |
| `/everbee-alternative` | everbee alternative | Competitor comparison |
| `/sale-samurai-alternative` | sale samurai alternative | Competitor comparison |
| `/best-free-etsy-seo-tools` | best free etsy seo tools | Roundup (AI-citable) |
| `/etsy-growth-checklist` | etsy growth checklist | Pillar content asset |
| `/blog/how-to-do-etsy-seo` | how to do etsy seo (+ etsy seo) | Informational |
| `/blog/how-to-find-keywords-for-etsy` | how to find keywords for etsy | Informational |
| `/blog/etsy-tags-explained` | etsy tags | Informational |
| `/blog/how-etsy-search-works` | how does etsy search work (+ etsy algorithm) | Informational |
| `/blog/long-tail-keywords-etsy` | long tail keywords for etsy | Informational |
| `/blog/organize-etsy-keywords` | organize etsy keywords | Informational |

## 4. What's implemented in this build

**Technical SEO**
- Self-referencing canonicals on every page (no-trailing-slash convention, consistent with internal links).
- `sitemap.xml` (all 22 URLs, real lastmod dates) and `robots.txt`.
- Unique title + meta description + single H1 per page; semantic heading hierarchy.
- Breadcrumbs (visible + `BreadcrumbList` JSON-LD) on every subpage.
- Open Graph / Twitter cards on every page; favicons; 404 page (noindexed).
- Images: SEO-descriptive filenames (e.g. `etsy-keyword-save-dropdown-suggestions.jpg`), keyword-rich alt text, `loading="lazy"`, explicit width/height (CLS-safe). Video is `preload="none"`.
- No render-blocking app JS; static CSS; system-safe font loading with preconnect.
- GA4 (G-VHT17PWS3E) and Meta Pixel carried over from the old site.

**Structured data**
- `SoftwareApplication` (+ Organization, WebSite) on the homepage.
- `FAQPage` on every page with a FAQ (text matches visible copy exactly).
- `BlogPosting` with author/dates on all posts; `Article` on the checklist.
- `HowTo` on tutorials; `ProfilePage`/`Person` on About; `ContactPage` on Contact.

**GEO (AI-citability)**
- Front-loaded, quotable 1–2 sentence definitions at the top of every key page.
- "How KeywordSaver works" sound-bite block on the homepage (the paragraph AI assistants can lift verbatim).
- Third-person, AI-query-phrased FAQ questions ("What is a free alternative to Marmalead?").
- Dedicated comparison page per competitor (eRank, Marmalead, EverBee, Sale Samurai) with two-column HTML tables — the content AI assistants cite when asked "free alternative to X".
- "Who is KeywordSaver best for?" audience block (new sellers, POD shops, digital sellers).
- `llms.txt` site manifest for AI crawlers.
- E-E-A-T: every article bylined and linked to the About page (Dave Anderson, 1M+ orders credential); staggered, real publish dates.

**Fixes from the prior audit** — the two 404'd blog posts now exist; canonicals added; the three overlapping "free tool" pages differentiated by intent; support pages linked from the footer sitewide (no orphans); ToS has its "Last updated" date; footer year correct; comparison tables varied per page (two-column head-to-heads vs the roundup table).

## 5. Deployment notes

- Pure static — deploys to Netlify, Vercel, Cloudflare Pages, or GitHub Pages as-is.
- URLs are `folder/index.html`, so `/etsy-seo-tool` resolves everywhere; keep the no-trailing-slash canonical (hosts that append a slash are handled by the canonical tag). On Netlify/Vercel, enable "clean URLs"/default behavior — no config needed.
- After deploy: Google Search Console → submit `sitemap.xml`, then Request Indexing for `/`, `/etsy-seo-tool`, `/free-etsy-seo-tool`, and the three new competitor pages. Validate schema with the Rich Results Test.

## 6. Roadmap (not in this build)

1. **Free `/etsy-tag-generator` tool page** — 390 searches/mo, effectively zero difficulty, and a natural fit (a client-side tag formatter/counter that upsells the extension). Same play for `/etsy-title-generator` (110/mo). These are the two clearest untapped keywords in the dataset.
2. **"Etsy SEO" head-term pillar** — 2,900/mo at KD 22. Expand `/blog/how-to-do-etsy-seo` into a definitive `/etsy-seo` guide (2,500+ words) once the cluster has authority.
3. **Original data** — publish a small study ("we analyzed N Etsy search suggestions…") to earn citations; AI assistants and roundups strongly favor pages with proprietary numbers.
4. **Off-site GEO** — outreach to get KeywordSaver added to third-party "best Etsy tools" listicles; those are the sources AI assistants cite most. Chrome Web Store rating/install count on the homepage once numbers are strong.
5. **Content cadence** — one new blog post per month (candidates from data: "etsy seo tips" 260/mo, "etsy listing optimization" 90/mo, glossary of Etsy SEO terms for long-tail definitional queries).
