# Task: refresh verified article sources
Owner agent: Main Agent
Depends on: none
Objective: Align section 3 of ARTICLE_BRIEF.md with source verification completed on 2026-11-18.
Inputs: docs/ARTICLE_BRIEF.md; docs/research/2026-11-18-keyword-content-sources.md
Owned files (may write): docs/ARTICLE_BRIEF.md; tasks/active/2026-11-30-refresh-verified-article-sources.md
Read-only files: docs/agent-workflows.md; docs/research/2026-11-18-keyword-content-sources.md
Acceptance criteria:
- Replace stale ASHA public URLs and distinguish CHSA as the AAC publisher.
- Add verified replacement sources and accurately mark blocked or unverified ones.
- Preserve only claims supported by the research file.
- Review the resulting section against the source research.
Status: done
