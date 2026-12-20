# Automated site review: `www.qase.io`

67 pages of `https://www.qase.io`, read on 2026-12-20 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (1)

The crawl followed each of these links and got an error or no answer. Open each one, then fix the link or the page it leads to.

- `https://help.qase.io/en/articles/12449284-aiden-what-s-new` answered 404; linked from /blog/q3-2025-qase-product-updates/; broken (SITE-33)

**1 major, 2 minor.** Not counted above: 2 minor findings marked unconfirmed \(SITE-24, SITE-29\), listed last \(security headers and security.txt: what every free site checker reports\). Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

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
- Images that do not load: 60 of the 287 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 313 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 313 addresses seen were asked, the most linked first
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

## What the crawl saw of the sitemap

The sitemap lists 343 addresses. Every one of them is linked from a page the crawl read. By kind of address:

- `/blog/*` 308 listed, 29 read, 279 linked but not read
- `/*` 20 listed, 20 read, 0 linked but not read
- `/comparisons/*` 7 listed, 7 read, 0 linked but not read
- `/solutions/*` 3 listed, 3 read, 0 linked but not read
- `/lp/*` 2 listed, 2 read, 0 linked but not read
- `/` 1 listed, 1 read, 0 linked but not read
- `/newsletter/*` 1 listed, 1 read, 0 linked but not read
- `/product/*` 1 listed, 1 read, 0 linked but not read

A page linked but not read was left by the page limit or because its kind had enough samples; a crawl with a higher page limit reads more.

## Major · SITE-33: 1 link to another site leads nowhere: the page is gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>1 link</summary>

- `https://help.qase.io/en/articles/12449284-aiden-what-s-new` answered 404; linked from /blog/q3-2025-qase-product-updates/

</details>

## Minor · SITE-13: 2 images on 1 page have no alt text

**Why it matters.** A screen reader reads the file name instead, or nothing; search engines lose the words that say what the image shows.

**Likely fix.** Add alt="what the image shows"; for an image that is decoration only, alt="".

<details open>
<summary>2 images</summary>

- `/` \`\<img src="/sor-graphic.svg"\>\`
- `/` \`\<img src="/ready-graphic.svg"\>\`

</details>

## Minor · SITE-41: 1 form field on 1 page has no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>1 form field</summary>

- `/blog/` \`\<input type="text"\>\`

</details>

## Minor · SITE-24: 3 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a script slipped in, the site framed in another to trick a click, a file's type guessed from its content\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>3 missing headers</summary>

- no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)
- no page of the site sends X-Content-Type-Options: nosniff \(without it, a browser may guess a file's type from its content\)

</details>

## Minor · SITE-29: The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
