# Task: picky-eating-autism article
Owner agent: Main Agent (coordination and integration)
Depends on: research-analyst evidence packet; user outline approval before drafting
Objective: Produce a source-backed, accessible SEO/GEO parent guide on picky eating and autism after the user approves its outline.
Inputs: `CLAUDE.md`; `docs/ARTICLE_BRIEF.md`; `docs/CONTENT_CALENDAR.md`; `SEO_KEYWORD_MAP.md`; `.claude/skills/article-production/SKILL.md`; `.claude/agents/research-analyst.md`; `.claude/agents/content-strategist.md`; `.claude/agents/qa-specialist.md`
Owned files (may write): `src/content/blog/picky-eating-autism-ot.md`; `SEO_KEYWORD_MAP.md`; `docs/CONTENT_CALENDAR.md`; licensed/approved asset under `src/assets/blog/` if selected; this task file
Read-only files: existing content, schemas, shared components, image sources until individually approved
Acceptance criteria:
- Research verifies authoritative sources and reports exact supported claims and access blockers.
- User approves the outline before any article draft is written.
- Every clinical/developmental/numerical claim is supported and cited; medical limits and referral guidance are clear.
- Media decision is documented; any selected asset has verified provenance, license/permission, credit, accurate alt, and useful caption where appropriate.
- Article follows the Article Brief and site audit; P-series review is supplemental.
- Build and audit results are reported after integration; no commit, push, or publish.

Station tracker:
| Station | Owner | Status | Output / blocker |
|---|---|---|---|
| Topic and keyword | Main Agent | done | `picky eating autism`; informational TOFU; unique slug confirmed; added to keyword map with volume/KD still unverified |
| Research packet | research-analyst | done | Directly checked NICHD, HealthyChildren/AAP, ASHA and CDC sources. AOTA/AAP Pediatrics returned 403; EatRight timed out; PubMed pages yielded cookie/search snippets only and are not cited. No prevalence or keyword metrics used. |
| Outline approval | Main Agent + user | done | Source-mapped outline approved by user; drafting may proceed. |
| Draft | content-strategist | done | Integrated at `src/content/blog/picky-eating-autism-ot.md`; 4 FAQs, 7 references, accurate visible-food alt; `draft: true`, `noindex: true`. |
| Claim and source review | research-analyst + Main Agent | done | Main Agent checked claims against the analyst's source findings; revised the OT/eating claim to cite CDC and avoid implying UAT offers feeding-specialty care. Separate analyst review attempt timed out. |
| Media plan and rights | Main Agent | done | User confirmed replacement food still-life is their own; visually confirmed and integrated at `src/assets/blog/picky-eating-autism-food-still-life.jpg`; original unverified image retained and not overwritten. QA still needs to check optimized rendition and rendering. |
| Editorial polish | content-strategist | done | Main Agent removed an unsupported OT-specific assertion; no `reviewedBy` added. |
| On-page and internal links | content-strategist + Main Agent | done | Title/description/summary and required metadata present; 4 descriptive internal destinations including OT service and `/contact/`. Build/audit remain pending. |
| QA and site verification | qa-specialist | done | Final build: 0 errors, 0 warnings, 1 hint; 74 pages built. Final audit: 74 pages, no issues. Supplied image generated in optimized renditions, including WebP 37 KB. Local preview at `/blog/picky-eating-autism-ot/` displays the article and correct image; no console errors. |
| Publication handoff | Main Agent + user | pending | Article is included in local production build with `draft: false` and `noindex: false`; site is not live-updated. User must review and carry out the repo's commit/deploy workflow. No commit or push by agent. |

Status: in_progress
Approval: outline=approved by user; publication=pending
