<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 2 of the site's own links redirect before they arrive (each only to add or drop a trailing slash)

Filed from the crawl of 2026-12-28, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://evinced.com/blog/false-negatives-the-hidden-cost-of-accessibility-bugs: 301 to /blog/false-negatives-the-hidden-cost-of-accessibility-bugs/; linked from /blog/how-fixing-an-accessibility-bug-can-cost-15000/
- https://evinced.com/blog/what-an-automation-company-learned-from-manual-audits: 301 to /blog/what-an-automation-company-learned-from-manual-audits/; linked from /blog/false-negatives-the-hidden-cost-of-accessibility-bugs/

## Items expected open

- `SITE-03-4308fd58` /blog/false-negatives-the-hidden-cost-of-accessibility-bugs: redirects (301) to https://evinced.com/blog/false-negatives-the-hidden-cost-of-accessibility-bugs/ (since 2026-12-28)
- `SITE-03-dfe3ea41` /blog/what-an-automation-company-learned-from-manual-audits: redirects (301) to https://evinced.com/blog/what-an-automation-company-learned-from-manual-audits/ (since 2026-12-28)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
