<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 31 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-22, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://www.compsych.com/services/mental-health-and-well-being-programs: 301 to /services/mental-health-and-well-being-programs/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/services/organizational-resiliency: 301 to /services/organizational-resiliency/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/services/health-navigation-and-advocacy: 301 to /services/health-navigation-and-advocacy/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/services/work-life-services: 301 to /services/work-life-services/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/compliance-corner-ada-and-direct-threat-balancing-safety-and-disability-rights-in-the-workplace/: 301 to /blog/compliance-corner-ada-and-direct-threat-balancing-safety-and-disability-rights-in-the-workplace/; linked from /sitemap/, /blog/compliance-corner/4/
- https://www.compsych.com/compliance-corner-ada-job-reassignment/: 301 to /blog/compliance-corner-ada-job-reassignment/; linked from /sitemap/, /blog/compliance-corner/4/
- https://www.compsych.com/huddlestermsofuse/: 301 to /privacy/huddlestermsofuse/; linked from /sitemap/
- https://www.compsych.com/simone-biles-has-destigmatized-mental-health-leave-for-millions-of-women/: 301 to /blog/simone-biles-has-destigmatized-mental-health-leave-for-millions-of-women/; linked from /sitemap/, /blog/12/
- https://www.compsych.com/compliance-corner-remember-the-importance-of-interactive-process/: 301 to /blog/compliance-corner-remember-the-importance-of-interactive-process/; linked from /sitemap/, /blog/compliance-corner/4/
- https://www.compsych.com/creating-mental-health-or-well-being-champion-program/: 301 to /blog/creating-mental-health-or-well-being-champion-program/; linked from /sitemap/
- https://www.compsych.com/circadian-health/: 301 to /blog/circadian-health/; linked from /sitemap/, /blog/11/
- https://www.compsych.com/resources/: 301 to /insights/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/four-strategies-to-beat-holiday-stress/: 301 to /blog/four-strategies-to-beat-holiday-stress/; linked from /sitemap/, /blog/11/
- https://www.compsych.com/empowering-your-journey-well-being-tips-for-navigating-perimenopause-and-menopause/: 301 to /blog/empowering-your-journey-well-being-tips-for-navigating-perimenopause-and-menopause/; linked from /sitemap/
- https://www.compsych.com/maternity-and-parental-leave-programs-part-1/: 301 to /blog/maternity-and-parental-leave-programs-part-1/; linked from /sitemap/, /blog/parential-leave-programs-part-2/
- https://www.compsych.com/caregiving-cliff/: 301 to /blog/caregiving-cliff/; linked from /sitemap/, /blog/11/, /blog/trends-bht/
- https://www.compsych.com/insights/all-blog-posts/: 301, 301 to /blog/; linked from /, /cookie-policy/, /about-us/ and 126 more
- https://www.compsych.com/celebrating-world-mental-health-day/: 301 to /blog/celebrating-world-mental-health-day/; linked from /sitemap/, /blog/12/
- https://www.compsych.com/increase-employee-engagement-with-well-being-coaching/: 301 to /blog/increase-employee-engagement-with-well-being-coaching/; linked from /sitemap/
- https://www.compsych.com/healthcare/: 301 to /industry/healthcare/; linked from /sitemap/, /services/mental-health-and-well-being-programs/, /services/organizational-resiliency/ and 2 more
- https://www.compsych.com/health-at-work-award-winners/: 301 to /blog/health-at-work-award-winners/; linked from /sitemap/
- https://www.compsych.com/supporting-retail-workers/: 301 to /blog/supporting-retail-workers/; linked from /sitemap/, /blog/11/
- https://www.compsych.com/now-and-then-the-world-in-1984-vs-2024/: 301 to /blog/now-and-then-the-world-in-1984-vs-2024/; linked from /sitemap/, /blog/11/
- https://www.compsych.com/empowered-leadership-coaching-experience/: 301 to /blog/empowered-leadership-coaching-experience/; linked from /sitemap/
- https://www.compsych.com/on-site-services/: 301 to /blog/on-site-services/; linked from /sitemap/
- https://www.compsych.com/stay-active-winter/: 301 to /blog/stay-active-winter/; linked from /sitemap/, /blog/11/
- https://www.compsych.com/newsroom/all-press-releases/: 301 to /all-press-releases/; linked from /contact-us/, /newsroom/, /press-release/compsych-corp-announces-2016-health-at-worksm-award-winners-city-of-houston-battelle-sunrise-medical-and-alligatortek/ and 17 more
- https://www.compsych.com/insights-downloads-form?cp_download=2026-Global-Trends-Whitepaper.pdf: 301 to /insights/insights-downloads-form/?cp_download=2026-Global-Trends-Whitepaper.pdf; linked from /insights/, /insights/all-insights/
- https://www.compsych.com/consumer-guide-to-ai/: 301 to /consumer-guide-to-ai-2/; linked from /press-release/compsych-unveils-well-being-in-the-age-of-ai-four-paths-to-healthy-use/
- https://www.compsych.com/parential-leave-programs-part-2/: 301 to /blog/parential-leave-programs-part-2/; linked from /power-of-integration-outcomes/
- https://www.compsych.com/trends-bht/: 301 to /blog/trends-bht/; linked from /blog/complete-behavioral-health/

## Items expected open

- `SITE-03-01da5e03` /increase-employee-engagement-with-well-being-coaching/: redirects (301) to https://www.compsych.com/blog/increase-employee-engagement-with-well-being-coaching/ (since 2026-12-22)
- `SITE-03-0ad82d88` /healthcare/: redirects (301) to https://www.compsych.com/industry/healthcare/ (since 2026-12-22)
- `SITE-03-22347ae2` /now-and-then-the-world-in-1984-vs-2024/: redirects (301) to https://www.compsych.com/blog/now-and-then-the-world-in-1984-vs-2024/ (since 2026-12-22)
- `SITE-03-26a102bc` /caregiving-cliff/: redirects (301) to https://www.compsych.com/blog/caregiving-cliff/ (since 2026-12-22)
- `SITE-03-2fc553b8` /services/mental-health-and-well-being-programs: redirects (301) to https://www.compsych.com/services/mental-health-and-well-being-programs/ (since 2026-12-22)
- `SITE-03-30379126` /celebrating-world-mental-health-day/: redirects (301) to https://www.compsych.com/blog/celebrating-world-mental-health-day/ (since 2026-12-22)
- `SITE-03-5784fae3` /insights/all-blog-posts/: redirects (301) to https://www.compsych.com/blog/ (since 2026-12-22)
- `SITE-03-5c4594a9` /compliance-corner-ada-and-direct-threat-balancing-safety-and-disability-rights-in-the-workplace/: redirects (301) to https://www.compsych.com/blog/compliance-corner-ada-and-direct-threat-balancing-safety-and-disability-rights-in-the-workplace/ (since 2026-12-22)
- `SITE-03-5f5679c6` /simone-biles-has-destigmatized-mental-health-leave-for-millions-of-women/: redirects (301) to https://www.compsych.com/blog/simone-biles-has-destigmatized-mental-health-leave-for-millions-of-women/ (since 2026-12-22)
- `SITE-03-6019be1c` /services/health-navigation-and-advocacy: redirects (301) to https://www.compsych.com/services/health-navigation-and-advocacy/ (since 2026-12-22)
- `SITE-03-68c87e5c` /huddlestermsofuse/: redirects (301) to https://www.compsych.com/privacy/huddlestermsofuse/ (since 2026-12-22)
- `SITE-03-6a653c2a` /empowering-your-journey-well-being-tips-for-navigating-perimenopause-and-menopause/: redirects (301) to https://www.compsych.com/blog/empowering-your-journey-well-being-tips-for-navigating-perimenopause-and-menopause/ (since 2026-12-22)
- `SITE-03-6caa860d` /circadian-health/: redirects (301) to https://www.compsych.com/blog/circadian-health/ (since 2026-12-22)
- `SITE-03-6f50aa24` /consumer-guide-to-ai/: redirects (301) to https://www.compsych.com/consumer-guide-to-ai-2/ (since 2026-12-22)
- `SITE-03-7088f4ea` /parential-leave-programs-part-2/: redirects (301) to https://www.compsych.com/blog/parential-leave-programs-part-2/ (since 2026-12-22)
- `SITE-03-77dfef7e` /newsroom/all-press-releases/: redirects (301) to https://www.compsych.com/all-press-releases/ (since 2026-12-22)
- `SITE-03-7cf2187e` /on-site-services/: redirects (301) to https://www.compsych.com/blog/on-site-services/ (since 2026-12-22)
- `SITE-03-82560571` /maternity-and-parental-leave-programs-part-1/: redirects (301) to https://www.compsych.com/blog/maternity-and-parental-leave-programs-part-1/ (since 2026-12-22)
- `SITE-03-8580f595` /compliance-corner-remember-the-importance-of-interactive-process/: redirects (301) to https://www.compsych.com/blog/compliance-corner-remember-the-importance-of-interactive-process/ (since 2026-12-22)
- `SITE-03-8c7a2fdc` /stay-active-winter/: redirects (301) to https://www.compsych.com/blog/stay-active-winter/ (since 2026-12-22)
- `SITE-03-b384246f` /supporting-retail-workers/: redirects (301) to https://www.compsych.com/blog/supporting-retail-workers/ (since 2026-12-22)
- `SITE-03-b4ccc7b8` /compliance-corner-ada-job-reassignment/: redirects (301) to https://www.compsych.com/blog/compliance-corner-ada-job-reassignment/ (since 2026-12-22)
- `SITE-03-b90b6d7a` /health-at-work-award-winners/: redirects (301) to https://www.compsych.com/blog/health-at-work-award-winners/ (since 2026-12-22)
- `SITE-03-c6354f9a` /trends-bht/: redirects (301) to https://www.compsych.com/blog/trends-bht/ (since 2026-12-22)
- `SITE-03-cd232bbf` /creating-mental-health-or-well-being-champion-program/: redirects (301) to https://www.compsych.com/blog/creating-mental-health-or-well-being-champion-program/ (since 2026-12-22)
- `SITE-03-d4f890e1` /resources/: redirects (301) to https://www.compsych.com/insights/ (since 2026-12-22)
- `SITE-03-dc2f2eef` /services/organizational-resiliency: redirects (301) to https://www.compsych.com/services/organizational-resiliency/ (since 2026-12-22)
- `SITE-03-e3b37fad` /four-strategies-to-beat-holiday-stress/: redirects (301) to https://www.compsych.com/blog/four-strategies-to-beat-holiday-stress/ (since 2026-12-22)
- `SITE-03-eddc672d` /insights-downloads-form?cp_download=2026-Global-Trends-Whitepaper.pdf: redirects (301) to https://www.compsych.com/insights/insights-downloads-form/?cp_download=2026-Global-Trends-Whitepaper.pdf (since 2026-12-22)
- `SITE-03-f3c062da` /services/work-life-services: redirects (301) to https://www.compsych.com/services/work-life-services/ (since 2026-12-22)
- `SITE-03-fe75d866` /empowered-leadership-coaching-experience/: redirects (301) to https://www.compsych.com/blog/empowered-leadership-coaching-experience/ (since 2026-12-22)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
