<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-02: 7 broken links: the site links to addresses that answer an error

Filed from the crawl of 2026-12-22, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix:** Point each link at a page that exists, or bring the page back (or redirect its old address to where it went).

**Where:**

- https://www.compsych.com/contact-form-progressive-muscle-relaxation/: answered 404; linked from /sitemap/
- https://www.compsych.com/compliance-corner-employee-pay-job-reassignment/: answered 404; linked from /sitemap/
- https://www.compsych.com/contact-form-gratitude/: answered 404; linked from /sitemap/
- https://www.compsych.com/contact-form-guided-breathing-exercise/: answered 404; linked from /sitemap/
- https://www.compsych.com/contact-form-mindfulness-practice/: answered 404; linked from /sitemap/
- https://www.compsych.com/mindfulness-activities/: answered 404; linked from /sitemap/
- https://www.compsych.com/privacy/switzerland-data-protection-notice/info@movis.ch: answered 404; linked from /privacy/switzerland-data-protection-notice/

## Items expected open

- `SITE-02-5554abcd` /contact-form-mindfulness-practice/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-788b8be5` /compliance-corner-employee-pay-job-reassignment/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-9065f640` /contact-form-progressive-muscle-relaxation/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-9386970a` /contact-form-gratitude/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-a20b5668` /contact-form-guided-breathing-exercise/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-b7c39728` /mindfulness-activities/: answers 404 (linked from /sitemap/) (since 2026-12-22)
- `SITE-02-e1f4432c` /privacy/switzerland-data-protection-notice/info@movis.ch: answers 404 (linked from /privacy/switzerland-data-protection-notice/) (since 2026-12-22)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
