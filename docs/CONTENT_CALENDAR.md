# Content Calendar — United Autism Therapy

Last updated: 2026-12-03. Owner: content lead. Cadence follows CONTENT_STRATEGY.md (2 articles per month, then 2–4 per month driven by Search Console data).

## How items move through the calendar

1. **Keyword** is taken from SEO_KEYWORD_MAP.md, or added there first with its cluster.
2. **Sources** must be fetched and checked before writing. Only facts from those pages, or from the verified list in docs/ARTICLE_BRIEF.md section 1, go into an article.
3. **Draft** follows docs/ARTICLE_BRIEF.md (frontmatter, summary, structure, word count).
4. **Build** passes `npm run build` and `npm run audit` with no errors.
5. **Review** by a named BCBA (and an SLP or OT for their topics) before `reviewedBy` is added. This review is recommended, not yet done for any article.

## Published in this run (drafts ready to commit)

| Publish date | Slug | Category | Primary keyword | Cluster / pillar | Funnel | Notes |
|---|---|---|---|---|---|---|
| 2026-11-09 | how-to-request-rcoc-intake-for-autism | parent-resources | rcoc intake autism | Parent resources / parent-training | MOFU | Source: RCOC intake pages (verified). Image is a placeholder from autism-support-orange-county-parents.jpg |
| 2026-11-16 | regional-center-eligibility-autism | autism | regional center eligibility autism | Autism / aba-therapy | MOFU | Source: RCOC Lanterman page (verified). Image placeholder from early-intervention-for-autism.jpg |
| 2026-11-18 | functional-communication-training-aba | aba-therapy | functional communication training | ABA therapy / aba-therapy | MOFU | Source: CDC treatment page (verified). Image placeholder from aba-therapy-goals.jpg |
| 2026-11-18 | autism-treatment-options | autism | autism treatment options | Autism / aba-therapy | TOFU | Sources: verified list in docs/research/2026-11-18-keyword-content-sources.md (CDC, NICHD, NIMH brochure, ASHA Practice Portal, CHSA AAC, Schreibman 2015, RCOC, FDA). Image placeholder from understanding-autism-spectrum-disorder.jpg. Same run: bcba-vs-rbt expanded ("ABA therapist") and what-age-to-start-aba-therapy expanded ("ABA therapy for toddlers"). Blocked/unverified, not used: AAP 2020 report, FDA HBOT/MMS/stem-cell pages, ABA hours per week, RBT eligibility details, DDS Early Start, DHCS BHT. |
| 2026-11-26 | what-happens-after-early-start-at-age-3 | parent-resources | early start transition at age 3 | Parent resources / parent-training | MOFU | Sources: docs/research/2026-11-26-three-articles-sources.md (RCOC pages and RCOC-hosted DDS packet, 2023 edition; CDC). DDS and ed.gov pages were blocked, so IDEA nine-month and late-referral rules are not stated. Recheck against the August 2025 DDS packet in a browser. Image placeholder from early-intervention-for-autism.jpg. |
| 2026-11-26 | echolalia-in-autism | speech-therapy | echolalia in autism | Speech / speech-language-therapy | TOFU | Sources: ASHA Practice Portal, Cohn 2022, Hanen, ZERO TO THREE, Cleveland Clinic, CDC. SLP review recommended. Image placeholder from speech-therapy-for-autism.jpg. |
| 2026-11-26 | stimming-in-autism | autism | stimming in autism | Autism / occupational-therapy | TOFU | Sources: APA blog, CDC, ASHA, NHS (UK), Kapp 2019, The Transmitter. No U.S. government stimming page found (stated in the article). SLP/OT review recommended. Image placeholder from sensory-processing-and-autism.jpg. |

Why these three: each targets a keyword that is not in SEO_KEYWORD_MAP.md's current table, so there is no cannibalization. Each is linked from at least one existing article or service page, or is linked from the other new articles. Add links from existing pages once the articles are live (see "Internal link follow-ups").

## Queue and drafts (not yet published)

| Target week | Candidate slug | Keyword | Status / blocker |
|---|---|---|---|
| 2026-12-07 | toilet-training-autism | toilet training autism | Parent resources (TOFU). Drafted; AAP/HealthyChildren guidance verified; build and audit pass. Clinical review remains pending. |
| 2026-12-04 | picky-eating-autism-ot | picky eating autism | Occupational Therapy (TOFU). Article is publication-ready locally: draft/noindex removed, user-owned replacement food still-life integrated, build and audit pass. Not live yet; deployment awaits the user's commit/push workflow. AOTA and AAP Pediatrics pages returned 403 and remain excluded; EatRight timed out and PubMed pages were snippet-only, so none are cited. OT review remains recommended before adding `reviewedBy`. |
| 2027-01-11 | commercial-insurance-aba-california | commercial insurance ABA California | Needs DMHC or other official source for plan rules. Do not name plans without verification. |

## Not scheduled (business input needed)

| Idea | Why it waits |
|---|---|
| Careers / RBT jobs in Westminster | Needs confirmed openings from the business. |
| Vietnamese- or Spanish-language pages | Needs verified bilingual staff. Do not publish language claims otherwise. |
| Team bios for /about/ | Needs real names and credentials from the business. The current template must not ship. |
| Visual schedules printable | Needs design work and a decision on whether to host a file. |
| Social skills groups | Not confirmed as a service. Do not target. |

## Internal link follow-ups (existing pages, after these articles are live)

- Add a link from `/blog/autism-support-orange-county-parents/` to `how-to-request-rcoc-intake-for-autism` in its RCOC section. This is an edit to an existing article, so the owner should approve it.
- Add a link from `/blog/early-intervention-for-autism/` to `regional-center-eligibility-autism` near the age-3 transition section.
- Add a link from `/blog/aba-therapy-goals/` or `/blog/how-does-aba-therapy-work/` to `functional-communication-training-aba`.

## Source problems found during this run

| URL in brief or repo | Status | Action |
|---|---|---|
| https://www.asha.org/public/speech/disorders/autism/ | 404 | Replace in docs/ARTICLE_BRIEF.md and in any article that cites it. |
| https://www.dds.ca.gov/services/early-start/ | 403 to automated fetch | Check manually in a browser before citing it. |
| https://www.aota.org/about/what-is-ot | 403 to automated fetch on 2026-12-03 (previously empty content) | Do not bypass or cite this page as re-verified; use accessible verified sources for any OT-adjacent claims. |
| https://publications.aap.org/pediatrics/article/145/1/e20193447/36917 | 403 on 2026-12-03 | Excluded; no claims from the report are used. |
| https://www.eatright.org/health/health-conditions/intellectual-and-developmental-disabilities/nutrition-for-your-child-with-autism-spectrum-disorder-asd | Timed out during fetch on 2026-12-03 | Not cited; re-check before relying on the page. |
| https://pubmed.ncbi.nlm.nih.gov/33666799/ and https://pubmed.ncbi.nlm.nih.gov/36356224/ | Cookie-only fetch; search-result snippets only on 2026-12-03 | Not cited or treated as verified source text; no claims from these reviews are used. |

## Measurement

- Track impressions and clicks in Search Console for the three new keywords at 8 weeks and 16 weeks after publication.
- Search volume for these keywords is **not verified**. The keyword map states that no paid keyword tool was used. Confirm volume in Google Keyword Planner before expanding a cluster.
- Re-check RCOC facts every 6 months, since eligibility pages and phone numbers can change.

## Publishing dates

The brief's example dates (2026-06-01 to 2026-09-30) are out of date. The dates above are scheduled publish dates, so the article list is in order. Update `date` in frontmatter if the schedule moves.
