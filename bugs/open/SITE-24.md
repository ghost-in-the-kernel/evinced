<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-24: Content-Security-Policy is sent in report-only mode, not enforced: unconfirmed (what every free site checker reports)

Filed from the crawl of 2026-12-28, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A report-only policy tells the browser to report what the policy would block, and to block nothing. It is the usual step before enforcing one: the site is part-way through adding the header, and until it is enforced, nothing limits which scripts a page may run.

**Likely fix:** Once the reports show no page needs more than the policy allows, send the same policy as Content-Security-Policy (the header name is the switch).

**Where:**

- the pages send Content-Security-Policy-Report-Only and no enforcing Content-Security-Policy

## Items expected open

- `SITE-24-cad315d8` content-security-policy: no page sends it (since 2026-12-28)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
