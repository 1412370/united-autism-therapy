# Task: toilet-training autism article
Owner agent: Main Agent (research coordination and integration)
Depends on: verified research-analyst findings before drafting
Objective: Produce the next scheduled SEO/GEO blog article on toilet training and autism, with an accessible non-clinical reader checklist and a properly licensed image.
Inputs: `CLAUDE.md`; `docs/ARTICLE_BRIEF.md`; `docs/CONTENT_CALENDAR.md`; `SEO_KEYWORD_MAP.md`; `docs/agent-workflows.md`; `.claude/agents/research-analyst.md`; `.claude/agents/content-strategist.md`; `.claude/agents/qa-specialist.md`
Owned files (may write): `src/content/blog/toilet-training-autism.md`; `SEO_KEYWORD_MAP.md`; `docs/CONTENT_CALENDAR.md`; licensed image under `src/assets/blog/` if a suitable candidate is verified; this task file
Read-only files: existing content, schemas, shared components, plugin files
Acceptance criteria:
- Research verifies sufficient authoritative sources; every clinical claim is evidence-backed and cited.
- Primary keyword ownership and slug are unique; keyword metrics are not invented.
- Article follows SEO/GEO, content, and frontmatter requirements in `docs/ARTICLE_BRIEF.md`.
- Reader checklist is accessible, unscored, non-clinical, and does not collect or transmit responses.
- Image source, license, creator, and attribution are verified and preserved; Muse is used only as a video reference workflow if an appropriate file is approved.
- `npm run build` and `npm run audit` pass; no commit or push.
Status: completed; clinical review remains pending
