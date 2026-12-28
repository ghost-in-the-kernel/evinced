<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-31: The site answers at two names, https://evinced.com and https://www.evinced.com, neither sending visitors to the other

Filed from the crawl of 2026-12-28, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search engines see every page twice, at two addresses, and split its ranking between them; links and shares point at both.

**Likely fix:** Pick one name and redirect the other to it with a 301 (one setting in most hosts and CDNs): https://www.evinced.com/ to https://evinced.com/, say.

**Where:**

- https://www.evinced.com/: answered 200 itself

## Items expected open

- `SITE-31-5f50548c` https://www.evinced.com: answers 200 itself, not sending visitors to https://evinced.com (since 2026-12-28)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
