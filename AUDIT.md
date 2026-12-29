# Automated site review: evinced.com

63 pages of `https://evinced.com`, read on 2026-12-29 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (3)

The crawl followed each of these links and got an error or no answer. Open each one, then fix the link or the page it leads to.

- `https://www.evinced.com/mcp-tools` answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more; broken (SITE-33)
- `https://www.evinced.com/chatbot` answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more; broken (SITE-33)
- `https://www.ejustice.just.fgov.be/cgi_loi/change_lg.pl?cn=2013022819&la=F&language=fr&table_name=loi` nothing takes the connection; linked from /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/; broken (SITE-33)

**2 major, 6 minor.** Not counted above: 1 minor and 1 info findings marked unconfirmed \(SITE-29, SITE-24\), listed last \(security.txt and security headers: what every free site checker reports\). Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 429 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 338 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 338 addresses seen were asked, the most linked first
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## Major · SITE-33: 3 links to other sites lead nowhere: the pages are gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>3 links</summary>

- `https://www.evinced.com/mcp-tools` answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- `https://www.evinced.com/chatbot` answered 404; linked from /blog, /blog/accessibility-where-and-when-it-counts/, /blog/2026-q2-new-product-and-feature-updates/, /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/, /blog/five-things-us-companies-should-know-about-the-eaa/ and 12 more
- `https://www.ejustice.just.fgov.be/cgi_loi/change_lg.pl?cn=2013022819&la=F&language=fr&table_name=loi` nothing takes the connection; linked from /blog/what-u-s-executives-need-to-know-about-eaa-enforcement/

</details>

## Major · SITE-07: 1 link or button on 1 page has nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>1 link or button</summary>

- `/blog/seven-reasons-why-wcag-isnt-enough-for-the-eaa/` \`\<a `` href="https://www.etsi.org/deliver/etsi_en/301500_301599…` ``

Each line stands for every one alike on a page: /blog/seven-reasons-why-wcag-isnt-enough-for-the-eaa/ has 2 like the one listed.

</details>

## Minor · SITE-17: 40 pages have no description for search results; 2 pages share a description with pages that differ

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details>
<summary>42 pages</summary>

- `/site-map` no meta description
- `/products/how-it-fits-together` no meta description
- `/learn` no meta description
- `/blog` no meta description
- `/careers` no meta description
- `/testimonials` no meta description
- `/privacy-policy` no meta description
- `/terms-of-use` no meta description
- `/oss-disclosure` no meta description
- `/products/mcp-tools` no meta description
- `/products/design-assistant` no meta description
- `/products/unit-tester` no meta description
- `/blog/accessibility-where-and-when-it-counts/` no meta description
- `/blog/2026-q2-new-product-and-feature-updates/` no meta description
- `/blog/what-u-s-executives-need-to-know-about-eaa-enforcement/` no meta description
- `/blog/five-things-us-companies-should-know-about-the-eaa/` no meta description
- `/products/flow-analyzer-for-mobile/product-documentation/android-connection-guide` no meta description
- `/products/site-scanner/trial-signup` no meta description
- `/blog/code-today-for-easier-accessibility-triage-tomorrow/` no meta description
- `/blog/how-fixing-an-accessibility-bug-can-cost-15000/` no meta description
- `/blog/the-promise-and-peril-of-prompting/` no meta description
- `/products/flow-analyzer-for-web/video-training` no meta description
- `/blog/false-negatives-the-hidden-cost-of-accessibility-bugs/` no meta description
- `/products/flow-analyzer-for-mobile/product-documentation/ios-connection-guide` no meta description
- `/products/site-scanner/video-training` no meta description
- `/learn-eula` no meta description
- `/products/flow-analyzer-for-mobile/product-documentation/overview-and-setup` no meta description
- `/products/site-scanner/product-documentation` no meta description
- `/products/flow-analyzer-for-web/product-documentation` no meta description
- `/products/flow-analyzer-for-mobile/product-documentation` no meta description
- `/products/debugger/product-documentation` no meta description
- `/careers/digital-accessibility-auditor` no meta description
- `/blog/the-end-of-guessing/` no meta description
- `/blog/seven-reasons-why-wcag-isnt-enough-for-the-eaa/` no meta description
- `/blog/the-heart-of-the-problem-with-llms/` no meta description
- `/blog/what-an-automation-company-learned-from-manual-audits/` no meta description
- `/blog/2026-q3-new-product-and-feature-updates/` no meta description
- `/blog/2025-q4-new-product-and-feature-updates/` no meta description
- `/blog/when-skills-are-not-enough/` no meta description
- `/blog/why-u-s-companies-need-to-pay-attention-to-the-eaa/` no meta description
- `/ai/remediation` shares \`Evinced uses a host of AI technologies to detect accessib...\`
- `/ai/monitoring` shares \`Evinced uses a host of AI technologies to detect accessib...\`

</details>

## Minor · SITE-16: 4 links on 1 page point to a part of the page that is not there

**Why it matters.** A visitor clicks and nothing happens: the link names a \#part no element on the page has.

**Likely fix.** Give the part it means the id the link names, or point the link at the right one.

<details open>
<summary>4 links</summary>

- `/privacy-policy` \`\<a href="\#ccpasection"\>\`
- `/privacy-policy` \`\<a href="\#bookmark=id.vx1227"\>\`
- `/privacy-policy` \`\<a href="\#bookmark=id.3fwokq0"\>\`
- `/privacy-policy` \`\<a href="\#contactdetailsccpa"\>\`

Each line stands for every one alike on a page: /privacy-policy has 7 like its 4 listed.

</details>

## Minor · SITE-01: 2 links to other sites answer an error code but show their pages

**Why it matters.** A visitor sees each page, but link checkers, search engines and monitoring trust the status: they treat these pages as missing. The other site serves them with an error code; the links on this site are not at fault.

**Likely fix.** Nothing on this site. If a page matters, tell the other site's owner that it answers an error code.

<details open>
<summary>2 links</summary>

- `https://hub.evinced.com/login?referrer=website-login` answers 404 but its script goes on to `https://auth.evinced.com/u/login/identifier`, titled \`Log in\`; linked from /, /site-map, /products/how-it-fits-together, /find-more-bugs, /get-organized and 58 more
- `https://hub.evinced.com/release-notes/evinced-harness%20for%20web` answers 404 but its script goes on to `https://auth.evinced.com/u/login/identifier`, titled \`Log in\`; linked from /blog/2026-q2-new-product-and-feature-updates/, /blog/2026-q3-new-product-and-feature-updates/, /blog/2025-q4-new-product-and-feature-updates/

</details>

## Minor · SITE-03: 2 of the site's own links redirect before they arrive \(each only to add or drop a trailing slash\)

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details open>
<summary>2 links</summary>

- `/blog/false-negatives-the-hidden-cost-of-accessibility-bugs` 301 to /blog/false-negatives-the-hidden-cost-of-accessibility-bugs/; linked from /blog/how-fixing-an-accessibility-bug-can-cost-15000/
- `/blog/what-an-automation-company-learned-from-manual-audits` 301 to /blog/what-an-automation-company-learned-from-manual-audits/; linked from /blog/false-negatives-the-hidden-cost-of-accessibility-bugs/

</details>

## Minor · SITE-15: 1 page has no main heading; 1 page has several main headings \(h1\)

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details open>
<summary>2 pages</summary>

- `/products/how-it-fits-together` no h1 with words shown
- `/learn-eula` 21 h1: \`Evinced Learn\`, \`LMS Content License\`, \`License Restrictions\`

</details>

## Minor · SITE-31: The site answers at two names, `https://evinced.com` and `https://www.evinced.com`, neither sending visitors to the other

**Why it matters.** Search engines see every page twice, at two addresses, and split its ranking between them; links and shares point at both.

**Likely fix.** Pick one name and redirect the other to it with a 301 \(one setting in most hosts and CDNs\): `https://www.evinced.com/` to `https://evinced.com/`, say.

<details open>
<summary>1 address</summary>

- `https://www.evinced.com/` answered 200 itself

</details>

## Minor · SITE-29: The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## Info · SITE-24: Content-Security-Policy is sent in report-only mode, not enforced: unconfirmed \(what every free site checker reports\)

**Why it matters.** A report-only policy tells the browser to report what the policy would block, and to block nothing. It is the usual step before enforcing one: the site is part-way through adding the header, and until it is enforced, nothing limits which scripts a page may run.

**Likely fix.** Once the reports show no page needs more than the policy allows, send the same policy as Content-Security-Policy \(the header name is the switch\).

<details open>
<summary>1 header</summary>

- the pages send Content-Security-Policy-Report-Only and no enforcing Content-Security-Policy

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
