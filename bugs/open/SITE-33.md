<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 4 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-28, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://hub.evinced.com/login?referrer=website-login: answered 404; linked from /, /site-map, /products/how-it-fits-together, /find-more-bugs, /get-organized and 58 more
- https://www.evinced.com/mcp-tools: answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- https://www.evinced.com/chatbot: answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- https://hub.evinced.com/release-notes/evinced-harness%20for%20web: answered 404; linked from /blog/2026-q2-new-product-and-feature-updates/, /blog/2026-q3-new-product-and-feature-updates/, /blog/2025-q4-new-product-and-feature-updates/

## Items expected open

- `SITE-33-430c1d12` https://hub.evinced.com/login?referrer=website-login: answers 404 (linked from /, /site-map, /products/how-it-fits-together, /find-more-bugs, /get-organized and 58 more) (since 2026-12-28)
- `SITE-33-78bbce23` https://www.evinced.com/chatbot: answers 404 (linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more) (since 2026-12-28)
- `SITE-33-8d1aed53` https://hub.evinced.com/release-notes/evinced-harness%20for%20web: answers 404 (linked from /blog/2026-q2-new-product-and-feature-updates/, /blog/2026-q3-new-product-and-feature-updates/, /blog/2025-q4-new-product-and-feature-updates/) (since 2026-12-28)
- `SITE-33-97894f40` https://www.evinced.com/mcp-tools: answers 404 (linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more) (since 2026-12-28)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
