# Anireil — Google Search Console progress

Last updated: 2026-12-07

## Goal

Help Google discover and correctly understand the official Anireil Community website:

- Website: https://anireilst.github.io/
- Google Search Console property: URL-prefix property `https://anireilst.github.io/`

## Changes published to the website

- PR [#16 — SEO: prepare Anireil for Google Search](https://github.com/anireilst/anireilst.github.io/pull/16) was merged into `main`.
  - Added page title, meta description, canonical URL and Open Graph / Twitter metadata.
  - Added Schema.org JSON-LD for `Organization` and `WebSite`.
  - Added canonical and social metadata to the rules page.
  - Added `robots.txt` and `sitemap.xml`.
  - Sitemap lists the homepage and `rules.html`.
  - Fixed the favicon MIME type.
- PR [#17 — SEO: verify Anireil in Google Search Console](https://github.com/anireilst/anireilst.github.io/pull/17) was merged into `main`.
  - Added the Google Search Console verification meta tag to the homepage `<head>`.
  - The verification token itself is intentionally not copied into this note.

## Google Search Console status

- Ownership verification: completed successfully.
- Sitemap URL: `https://anireilst.github.io/sitemap.xml`.
- Sitemap live inspection: Google Inspection Tool fetched it with HTTP `200 OK`, content type `application/xml`.
- The inspected XML contains two URLs:
  - `https://anireilst.github.io/`
  - `https://anireilst.github.io/rules.html`
- Important distinction: the Sitemap report previously showed “Не удалось обработать файл Sitemap” / “Не получено”. The live URL inspection later succeeded, but that does not by itself prove that the background Sitemap report has finished processing. Recheck the Sitemap report separately.
- Homepage live inspection:
  - URL: `https://anireilst.github.io/`
  - HTTP `200 OK`, content type `text/html`.
  - Crawling allowed: yes.
  - Fetch successful: yes.
  - Indexing allowed: yes.
  - User-declared canonical URL: `https://anireilst.github.io/`.
- Before the manual request, the indexed-data report said “URL неизвестен Google” and showed no previous crawl.
- Manual indexing request for the homepage was accepted. Search Console confirmed: “URL добавлен в приоритетную очередь сканирования.”

## Important: current state

The homepage is **not yet confirmed as indexed**. Acceptance of the request only means that Google added it to its crawl queue; it does not guarantee indexing or a position in search results.

Do not repeatedly submit the same indexing request. Wait for Google to crawl and process the page, then check:
1. URL Inspection for the homepage using indexed data.
2. Indexing → Pages report.
3. Sitemaps report for the processing result and discovered URL count.

## Technical issues observed during live homepage inspection

The page itself returned HTTP 200 and was eligible for indexing, but Google Inspection Tool reported one failed resource out of 15 and JavaScript console errors:

1. Google authentication configuration request failed:
   - Request: `https://anireil-bot-0ygc.onrender.com/api/auth/google/config`
   - Browser console reported a CORS block because the response did not include `Access-Control-Allow-Origin` for origin `https://anireilst.github.io`.
   - `initGoogleAuth` then failed with `TypeError: Failed to fetch`.
2. Analytics chart loader error:
   - `loadChart` threw `Cannot set properties of null (setting 'textContent')`.

These errors did not prevent Google Inspection Tool from fetching the homepage or confirming that indexing is allowed. They should still be investigated separately because they may affect site functionality.

## Next work

- Wait for the initial crawl; do not submit duplicate indexing requests.
- Recheck Sitemap processing and the indexed-data status of the homepage.
- Diagnose and fix the Google-auth CORS configuration in the Anireil API, with the exact production origin allowlisted.
- Fix the chart loader so it safely handles a missing chart element.
- After fixes, validate the affected site functionality and rerun live URL inspection.

## Working agreement

Prefer correctness over speed. Inspect the existing implementation before changing it, work in a separate branch, run relevant checks, and leave changes for review before merging into `main`.
