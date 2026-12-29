<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 3 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-28, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://www.evinced.com/mcp-tools: answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- https://www.evinced.com/chatbot: answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- https://www.ejustice.just.fgov.be/cgi_loi/change_lg.pl?cn=2013022819&la=F&language=fr&table_name=loi: nothing takes the connection; linked from /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/

## Items expected open

- `SITE-33-1e0e321b` https://www.ejustice.just.fgov.be/cgi_loi/change_lg.pl?cn=2013022819&la=F&language=fr&table_name=loi: gave no answer (linked from /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/) (since 2026-12-29)
- `SITE-33-78bbce23` https://www.evinced.com/chatbot: answers 404 (linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more) (since 2026-12-28)
- `SITE-33-97894f40` https://www.evinced.com/mcp-tools: answers 404 (linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more) (since 2026-12-28)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
