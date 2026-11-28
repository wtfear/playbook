---
title: "Criteria: Web Technical SEO (WEB-SEO)"
document_type: reference
category: "01-development-and-engineering"
status: proposed
owner: null
last_reviewed: null
related_documents:
  - "./README.md"
  - "../types/web.md"
  - "../../04-engineering-standards/technical-seo-and-web-discoverability.md"
  - "../../../../research/rn-01-google-search-central-technical-seo.md"
---

# Criteria: Web Technical SEO (`WEB-SEO`)

> [!NOTE]
> **Candidate Practice / Proposed Scaffolding (DRAFT):** Proposed background criteria for `WEB-SEO.01`–`WEB-SEO.22`. Not approved agency policy until marked `status: approved`.

---

### WEB-SEO.01 - Staging and test sites blocked from search engines (login or noindex), and production confirmed not blocked at release
- **Tag:** M — Prevents staging sites from leaking into search results and prevents accidental de-indexing of production at launch.
- **Why required:** Unprotected staging environments get indexed as duplicate or broken versions of the client's brand, while leftover `noindex` headers or `Disallow: /` rules pushed to production can erase a client's entire organic search traffic overnight.
- **Satisfied when:** Staging/preview hostnames require authentication or return `X-Robots-Tag: noindex, nofollow` (and `Disallow: /` in `robots.txt`), AND production returns HTTP `200` without `noindex` meta/header tags and without `Disallow: /` on public routes at release.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Google Search Central "Block Search indexing with noindex" (`https://developers.google.com/search/docs/crawling-indexing/block-indexing`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether staging uses HTTP Basic Auth / SSO login (preferred so crawlers cannot fetch pages at all) or `X-Robots-Tag: noindex` (Development).
- **N/A when:** Internal-only web applications behind authentication on all environments (verify production login gate instead).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Indexation Controls"). Confidence: `REPO`.

### WEB-SEO.02 - Important content visible to crawlers (server-rendered or pre-rendered), not only after client-side JavaScript runs
- **Tag:** C:SEO — Ensures search and AI crawlers can read primary content reliably without depending on delayed JavaScript rendering.
- **Why required:** Crawlers that do not execute JavaScript—or that defer JS rendering to a secondary queue—miss or delay indexing critical product, marketing, and documentation text when it only exists after client-side hydration.
- **Satisfied when:** Fetching public indexable URLs with `curl` (or viewing raw HTTP response HTML with JS disabled) contains the primary headings, body copy, canonical tag, and internal navigation links in the initial HTML document.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Google Search Central JavaScript SEO Basics (`https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** SSR vs. SSG/ISR rendering strategy per route type (Development).
- **N/A when:** `SEO` flag is off or pages are behind authentication.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Rendering & Crawlability"); `research/rn-01-google-search-central-technical-seo.md`. Confidence: `REPO`.

### WEB-SEO.03 - Unique, descriptive title and meta description on each page
- **Tag:** C:SEO — Prevents duplicate snippet collisions and improves search result click-through clarity.
- **Why required:** Duplicate or missing `<title>` and `<meta name="description">` tags cause search engines to synthesize arbitrary snippets and weaken page-level relevance signals.
- **Satisfied when:** Automated crawl of all public indexable URLs shows every page has a non-empty, unique `<title>` and `<meta name="description">`, with dynamic templates interpolating the page entity name rather than falling back to a static site-wide string.
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Reference values:** Google Search Central "Influencing your title links in search results" (`https://developers.google.com/search/docs/appearance/title-link`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Title suffix format (e.g., `Page Title | Brand`) and CMS fallback pattern (Development with Marketing).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Metadata & Semantics"). Confidence: `REPO`.

### WEB-SEO.04 - One main heading per page and a logical heading order
- **Tag:** C:SEO — Establishes clear document hierarchy for both search crawlers and screen-reader navigation.
- **Why required:** Multiple `<h1>` elements or skipped heading levels (`<h1>` straight to `<h4>` for styling) obscure the primary topic of the page and break assistive-technology landmark navigation.
- **Satisfied when:** HTML inspection of each page template confirms exactly one visible `<h1>` describing the page's primary subject and sequential heading levels (`h1` -> `h2` -> `h3`) without skipped levels used purely for visual sizing.
- **Evidence:** Versioned Markdown document, ADR, or PR-reviewed specification in the repository.
- **Reference values:** WCAG 2.2 Info and Relationships (1.3.1) and Headings and Labels (2.4.6) (`https://www.w3.org/TR/WCAG22/`, W3C — reference, not policy).
- **Decide per project:** none
- **N/A when:** `SEO` flag is off (note: heading order still applies under `WEB-UX` accessibility).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2); `ux-ui-and-accessibility.md`. Confidence: `REPO`.

### WEB-SEO.05 - Clean, stable URLs; one canonical version of each page; one preferred host (www or non-www, HTTPS)
- **Tag:** C:SEO — Consolidates ranking signals and prevents split indexing across hostnames, protocols, and trailing-slash variants.
- **Why required:** Serving the same page at `http://`, `https://www.`, `https://`, and with/without trailing slashes splits link equity and wastes crawl budget across duplicate URLs.
- **Satisfied when:** Non-preferred host/protocol variants (`www` vs. apex, `http` vs. `https`) issue `301`/`308` redirects to the single preferred HTTPS host, trailing-slash behavior is consistent, and every indexable page outputs a self-referencing `<link rel="canonical" href="https://...">` with an absolute URL.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Google Search Central "Consolidate duplicate URLs" (`https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Preferred canonical host (`www` vs. apex) and trailing-slash convention (Development with client/Marketing).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Canonicalization"). Confidence: `REPO`.

### WEB-SEO.06 - XML sitemap generated, listed in robots.txt, and submitted to search consoles
- **Tag:** C:SEO — Accelerates discovery of new and updated URLs and surfaces indexation errors in search consoles.
- **Why required:** Without an up-to-date XML sitemap, deep or newly published pages can take weeks to be discovered, and search consoles cannot report per-sitemap indexation coverage.
- **Satisfied when:** `/sitemap.xml` (or sitemap index) returns HTTP `200` with `application/xml`, lists only canonical `200`-status indexable URLs (excluding `noindex`, `3xx`, and `4xx` URLs), is referenced via a `Sitemap:` directive in `robots.txt`, and is submitted in Google Search Console (and Bing Webmaster Tools if agreed).
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Reference values:** Sitemaps.org protocol limit: max `50,000` URLs and `50 MB` (`52,428,800` bytes) uncompressed per sitemap file (`https://www.sitemaps.org/protocol.html`, Sitemaps.org, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether sitemap is generated dynamically on request, at build time, or via scheduled regeneration (Development).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2); `research/rn-01-google-search-central-technical-seo.md`. Confidence: `REPO`.

### WEB-SEO.07 - robots.txt reviewed and not blocking needed resources
- **Tag:** C:SEO — Prevents crawlers from being blocked from CSS, JS, images, or public routes needed to render and index pages.
- **Why required:** Disallowing `/assets/`, `/_next/`, `/api/`, or public folders in `robots.txt` prevents search engines from rendering page layouts or indexing valid pages.
- **Satisfied when:** `https://<prod-host>/robots.txt` returns HTTP `200`, is under `500 KiB` (RFC 9309), does not disallow CSS/JS/image assets required for rendering, blocks only intended non-public utility paths (e.g., `/admin/`, internal search parameters if agreed), and passes a robots.txt tester check.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** RFC 9309 Robots Exclusion Protocol (`500 KiB` / `512,000` bytes max file size) (`https://www.rfc-editor.org/rfc/rfc9309`, IETF, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which internal search, cart, or admin paths should be disallowed vs. `noindex`ed (Development with Marketing).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2); `research/rn-01-google-search-central-technical-seo.md`. Confidence: `EXTERNAL`.

### WEB-SEO.08 - Correct 404 or 410 status for missing pages (no "soft 404" pages)
- **Tag:** C:SEO — Stops search engines from indexing error pages and wasting crawl budget on nonexistent URLs.
- **Why required:** Returning HTTP `200` with a "Not Found" message or redirecting all unknown URLs to the homepage creates soft 404s that pollute search indexes and confuse users.
- **Satisfied when:** Requesting a nonexistent path (e.g., `/this-page-does-not-exist-check`) returns HTTP `404` or `410` status code in the server response headers alongside the custom error page UI.
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Reference values:** Google Search Central "Soft 404 errors" (`https://developers.google.com/search/docs/crawling-indexing/http-network-errors`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** `404` vs. `410` for permanently removed legacy resources (Development).
- **N/A when:** `SEO` flag is off (note: `WEB-UX.06` still requires custom 404 UI).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.09 - Image alt text and descriptive file names
- **Tag:** C:SEO — Makes visual content indexable in image search and accessible to screen readers.
- **Why required:** Generic filenames (`IMG_1234.jpg`) and empty `alt` attributes deprive crawlers of context for image search and block screen-reader users from understanding meaningful visuals.
- **Satisfied when:** Meaningful content images have descriptive `alt` attributes (decorative images use `alt=""`) and CMS/static media assets use readable kebab-case filenames rather than camera/hash defaults where managed by templates or editors.
- **Evidence:** PR link, configuration inspection note, or verification output in the project record.
- **Reference values:** Google Image SEO best practices (`https://developers.google.com/search/docs/appearance/google-images`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Whether CMS enforces required `alt` text on upload/publish (Development with client).
- **N/A when:** `SEO` flag is off (note: `alt` text for accessibility still applies under `WEB-UX`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.10 - Mobile-friendly layout and acceptable Core Web Vitals (see `WEB-PRF`)
- **Tag:** C:SEO — Meets mobile-first indexing and page-experience ranking signals.
- **Why required:** Search engines evaluate sites primarily via mobile crawling and use Core Web Vitals (`LCP`, `INP`, `CLS`) as page-experience signals; slow or shifting mobile pages lose visibility and conversions.
- **Satisfied when:** Key page templates pass mobile viewport/tap-target checks without horizontal overflow and meet the project's agreed Core Web Vitals targets (`WEB-PRF`); Google's "Good" thresholds (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at the 75th percentile) are cited as **external Google Search Central / web.dev reference benchmarks (time-sensitive)** rather than fixed agency SLA policy unless adopted per project.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** External Google Search Central / web.dev Core Web Vitals reference benchmarks (time-sensitive): `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at 75th percentile (`https://web.dev/articles/vitals`, Google, accessed 2026-11-28 — external reference, not invented agency policy).
- **Decide per project:** Agreed performance budget and target device/network profile (`WEB-PRF`, Development with client).
- **N/A when:** `SEO` flag is off (note: performance checks still apply under `WEB-PRF`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2); `performance-and-capacity.md`. Confidence: `EXTERNAL`.

### WEB-SEO.11 - Social share tags (Open Graph, Twitter cards)
- **Tag:** C:SEO — Controls link previews when pages are shared on social platforms, Slack, and messaging apps.
- **Why required:** Missing `og:title`, `og:description`, `og:image`, and `twitter:card` metadata causes shared links to render broken or unbranded previews.
- **Satisfied when:** Every public page template renders valid `og:title`, `og:description`, `og:url`, `og:type`, absolute `og:image` URL (returning HTTP `200`), and `twitter:card` meta tags, verified via a link-preview validator.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Open Graph Protocol (`https://ogp.me/`, OGP, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Default fallback social share image when a page has no custom image (Development with Marketing/client).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.12 - Structured data where it fits (local business, product, article, FAQ), validated
- **Tag:** C:SEO — Enables rich search snippets and machine-readable entity understanding without syntax errors.
- **Why required:** Malformed JSON-LD or mismatched structured data causes search engines to ignore rich-result eligibility or issue manual structured-data penalties.
- **Satisfied when:** Applicable JSON-LD schema blocks (`Organization`, `LocalBusiness`, `Product`, `Article`, `BreadcrumbList`, etc.) match the visible page content and pass schema/rich-result validation with zero syntax errors.
- **Evidence:** Database schema/migration file and PR review or query-plan verification.
- **Reference values:** Google Search Central Structured Data Guidelines (`https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which Schema.org types apply to the client's content model (Development with Marketing).
- **N/A when:** `SEO` flag is off or the site has no content types eligible for structured data.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Metadata & Semantics"). Confidence: `REPO`.

### WEB-SEO.13 - Internal links and breadcrumbs make pages reachable within a few clicks
- **Tag:** C:SEO — Ensures crawlers and users can discover deep pages through crawlable `<a href>` links.
- **Why required:** Orphan pages or navigation built solely with JavaScript `onClick` handlers without `<a href>` attributes prevent crawlers from discovering and passing link equity to key pages.
- **Satisfied when:** Site crawl shows zero orphan indexable pages (excluding deliberate landing pages agreed with Marketing), navigation and breadcrumbs use standard `<a href>` links, and key pages are reachable from the homepage within the agreed click depth (commonly <= 3–4 clicks).
- **Evidence:** Database schema/migration file and PR review or query-plan verification.
- **Reference values:** Google Search Central "Make your links crawlable" (`https://developers.google.com/search/docs/crawling-indexing/links-crawlable`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Maximum acceptable click depth and breadcrumb structure (Development with Marketing).
- **N/A when:** `SEO` flag is off or single-page landing microsites with one route.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.14 - Duplicate content from URL parameters, filters, and pagination handled
- **Tag:** C:SEO — Prevents faceted filters, sort parameters, and pagination from generating thousands of duplicate indexed URLs.
- **Why required:** Uncontrolled query parameters (`?sort=`, `?color=`, `?utm_source=`) create combinatorial URL explosions that dilute ranking signals and exhaust crawl budget.
- **Satisfied when:** Filter/sort/tracking query parameter URLs either canonicalize to the clean base URL, carry `noindex, follow`, or use clean crawlable pagination (`<a href>` links with self-referencing canonicals per page as recommended by Google).
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Google Search Central "Pagination, incremental page loading, and Search" (`https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Which filter combinations deserve indexable landing pages vs. canonicalization/noindex (Development with Marketing).
- **N/A when:** `SEO` flag is off or the site has no parameterized filtering, search, or pagination.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.15 - Search console accounts connected and owned by the client
- **Tag:** C:SEO — Ensures the client retains permanent ownership of search performance data and indexing alerts.
- **Why required:** If search console properties are verified only under an agency personal account, the client loses historical search telemetry and critical security/manual-action notifications after handoff.
- **Satisfied when:** Google Search Console property is verified under a client-owned Google account (with agency access granted as delegated user/owner during the engagement) and domain ownership is confirmed.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Google Search Console property verification (`https://support.google.com/webmasters/answer/9008080`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Verification method (DNS TXT record preferred for domain properties) and Bing Webmaster Tools inclusion (Development with client/Marketing).
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.16 - Sitemap submitted and canonical host verified at release
- **Tag:** C:SEO — Confirms post-launch crawl discovery immediately after DNS cutover.
- **Why required:** Even when `/sitemap.xml` exists on staging, DNS cutover or production caching changes can break sitemap delivery or canonical redirects at launch.
- **Satisfied when:** Immediately after production release, `/sitemap.xml` is submitted in Search Console and returns `Success` / fetched status, and `curl -I` checks confirm all non-canonical host variants redirect cleanly to the verified canonical host.
- **Evidence:** HTTP response/header capture or validator output from staging/production.
- **Reference values:** Google Search Console Sitemaps report (`https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** none
- **N/A when:** `SEO` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.17 - 301 redirect map from every old URL to its new equivalent, tested before and after launch
- **Tag:** C:MIGRATION — Preserves existing organic rankings, backlinks, and user bookmarks during a site redesign or platform migration.
- **Why required:** Launching a new URL structure without `301` redirects breaks inbound backlinks, causes immediate traffic drops, and generates spikes of `404` errors in search consoles.
- **Satisfied when:** A complete old-URL-to-new-URL `301` redirect mapping table is implemented, automated HTTP tests verify every mapped old URL returns `301` (or `308`) directly to the final `200` destination (zero multi-hop redirect chains or redirect loops) on staging and again on production after cutover.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Google Search Central "Site moves with URL changes" (`https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Cutoff threshold for low-value legacy query URLs vs. explicit `410` removals (Development with Marketing/client).
- **N/A when:** `MIGRATION` flag is off (greenfield domain with no prior indexed URLs).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Site Migrations"). Confidence: `REPO`.

### WEB-SEO.18 - High-traffic and ranking pages preserved or redirected; rankings and traffic monitored after launch
- **Tag:** C:MIGRATION — Prevents silent post-launch organic traffic loss on revenue-driving pages.
- **Why required:** Even with a redirect map, accidental content removal, changed title tags, or blocked crawlers on top landing pages can cause severe traffic loss if nobody monitors post-launch telemetry.
- **Satisfied when:** Pre-launch baseline of top organic landing pages (from Search Console / analytics) is mapped and verified live/redirected on production, and a post-launch monitoring window is scheduled with Marketing/client to review 404 logs, index coverage, and organic traffic trends.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **Reference values:** Google Search Central "Monitor your site move" (`https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Length of post-launch monitoring window and escalation owner (Development with Marketing/Project Delivery).
- **N/A when:** `MIGRATION` flag is off.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2, "Site Migrations"). Confidence: `REPO`.

### WEB-SEO.19 - Language URL structure and hreflang set
- **Tag:** C:MULTILANG — Routes users and search engines to the correct language/regional version and prevents cross-locale duplicate penalties.
- **Why required:** Without distinct crawlable URLs per locale and bidirectional `hreflang` annotations, search engines serve the wrong language version to users or treat translated/regional variants as duplicates.
- **Satisfied when:** Each language/region uses a distinct crawlable URL structure (subdirectories `/en/`, `/fr/`, subdomains, or ccTLDs — not cookie/IP-only switching), and every localized page outputs valid reciprocal `<link rel="alternate" hreflang="...">` tags (plus `x-default` where configured) pointing to canonical URLs.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **Reference values:** Google Search Central "Localized versions of your pages" (`https://developers.google.com/search/docs/specialty/international/localized-versions`, Google, accessed 2026-11-28 — reference, not policy).
- **Decide per project:** Subdirectory vs. subdomain vs. ccTLD URL architecture and `x-default` fallback locale (Development with client/Marketing).
- **N/A when:** `MULTILANG` flag is off (single-language site).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.20 - Local SEO data consistent (name, address, phone), coordinated with Marketing
- **Tag:** O — Strengthens local search entity consistency when the client operates physical locations.
- **Why required:** Inconsistent Name, Address, Phone (NAP) strings across website footers, contact pages, and `LocalBusiness` JSON-LD weaken local pack signals.
- **Satisfied when:** Footer/contact page NAP text and `LocalBusiness` structured data match the exact strings in the client's Google Business Profile as confirmed with Marketing.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **N/A when:** Client has no physical service locations or Marketing manages local SEO separately.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2); category boundary with Marketing (`README.md`). Confidence: `REPO`.

### WEB-SEO.21 - Rich-result testing
- **Tag:** O — Verifies eligibility for enhanced search result features beyond basic schema syntax validation.
- **Why required:** Schema that is valid JSON-LD can still miss Google-specific required properties for rich-result eligibility (e.g., product price/availability or FAQ fields).
- **Satisfied when:** Representative URLs for each structured-data template pass Google's Rich Results Test with zero errors for the targeted rich-result types.
- **Evidence:** Automated test suite output or CI pipeline run link attached to PR/release.
- **N/A when:** Site does not target Google Rich Results features.
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.

### WEB-SEO.22 - Ongoing indexing and crawl-error monitoring
- **Tag:** O — Catches post-launch regressions, accidental `noindex` deployments, and rising `4xx`/`5xx` crawl errors early.
- **Why required:** Content edits, plugin updates, or template changes after launch frequently introduce broken links or indexation drops that go unnoticed without scheduled monitoring.
- **Satisfied when:** Search Console email alerts are enabled for the client/retainer team and a recurring crawl/index-coverage check is included in the maintenance runbook or Marketing handoff.
- **Evidence:** Signed client/stakeholder approval or written sign-off record in project tracker.
- **N/A when:** One-off project with no post-launch maintenance or retainer agreement (`CORE-MNT`).
- **Basis:** `categories/01-development-and-engineering/04-engineering-standards/technical-seo-and-web-discoverability.md` (Sec 2). Confidence: `REPO`.
