---
name: article-production
description: Step-by-step workflow for producing one new blog article for the United Autism Therapy website, from keyword selection through source verification, drafting, self-check and build. Use when asked to write or add a blog article.
---

# Article production

Use this skill for one article at a time. Rules and facts come from `docs/ARTICLE_BRIEF.md`, not from this file.

## Stations and gates

Run every station in order. Record each station's status, output, blockers, and approval state in the task file described in `docs/agent-workflows.md`. Do not start a downstream station until its gate passes. A blocked station stays blocked; record the reason in `docs/CONTENT_CALENDAR.md` when it concerns a source or publication dependency.

1. **Topic and keyword — Main Agent.** Select the next calendar topic or confirm the user's request. Check keyword ownership in `SEO_KEYWORD_MAP.md`, slug uniqueness in `src/content/blog/`, and read the required `docs/ARTICLE_BRIEF.md` sections. Gate: topic, intent, audience, slug, and brief constraints recorded.
2. **Research packet — research-analyst.** Verify primary sources and search intent/related phrasing as available. Return exact URLs, what each source supports, claims not supported, and access blockers. Do not invent volume or difficulty. Gate: enough accessible evidence to support the proposed article; otherwise stop and report the blocker.
3. **Outline approval — content-strategist, then Main Agent/user.** The strategist prepares a concise outline from the research packet: answer, sections, intended claims/sources, internal links, and proposed reader interaction/media needs. The Main Agent presents it for approval. Gate: user explicitly approves the outline before drafting.
4. **Draft — content-strategist.** Draft only from the approved outline, Article Brief, and verified research packet. Follow the current brief for word count, structure, metadata, citations, and voice. Do not add unsourced claims. Gate: complete draft and self-check returned to Main Agent.
5. **Claim and source review — research-analyst + Main Agent.** The analyst checks each clinical, developmental, numerical, and attributed claim against the cited source and reports verified/unsupported claims and citation gaps. The content-strategist or Main Agent revises the draft; the analyst does not edit files. Gate: no unresolved material claim or citation gap.
6. **Media plan and rights — Main Agent, with strategist's recommendations.** For every article, record whether additional inline images or diagrams help the reader and why; do not require one image per H2. The Article Brief's featured-image field remains required unless the Main Agent obtains approval for an exception. Before using an asset, identify its original source and creator (when available) and verify permission or license terms from the source or rights holder; a missing watermark, logo, or visible credit does not establish ownership or permission. Follow license terms, including required attribution, and keep provenance and credit information. Do not remove watermarks, source marks, or credits to conceal origin or avoid attribution. Editing or cropping an asset is allowed only when the rights holder's permission/license allows it, and it never removes the obligation to credit. If permission or terms cannot be verified, do not use the asset; find a properly licensed alternative or request approval to proceed without an image. Use accurate alt text; add a caption when it provides context beyond the alt. Check the optimized published rendition's format, dimensions, and file size (prefer WebP and under 150 KB where practical), and review privacy, dignity, and non-stigmatizing representation. Do not describe AI-generated imagery as real photography. Gate: rights, metadata and any required attribution are verified, or the article proceeds without the asset under an approved exception.
7. **Editorial polish — content-strategist.** Improve clarity, voice, readability, and remove filler without changing verified meaning, adding facts, or weakening safety caveats. Gate: final copy remains aligned with the sources, approved outline, and Article Brief.
8. **On-page and internal links — content-strategist + Main Agent.** Check title, description, H1, headings, internal links, schema-relevant frontmatter, and destination validity. Run `anthropic-skills:seo-onpage-checklist` when available and report its findings separately. The repository's Article Brief and audit requirements take precedence: title ≤60 characters and description 120–160 characters (prefer the Brief's 140–160 target); do not adopt recommendations that conflict with those rules. Gate: required fields and links comply, and remaining recommendations are addressed or explicitly accepted by the Main Agent/user.
9. **QA and site verification — qa-specialist (read-only).** Run the `site-verification` sequence after integration. Check build, audit, metadata, canonical/sitemap, schema, internal links, image rendering/alt/dimensions, accessibility, and responsive behavior relevant to the change. Gate: report actual results; failures return to the owning station for correction and re-check.
10. **Publication handoff — Main Agent/user.** Present the final article, source/media notes, and QA report for human review. Stop before publication, commit, or push unless the user separately authorizes that action.

## Steps

The station gates above replace a draft-first workflow. Content-strategist has no web access or shell; Main Agent supplies verified sources, secures outline approval, and handles any media research or asset integration that requires external access. QA remains read-only.

## Self-check

Use the self-check in `docs/ARTICLE_BRIEF.md` and the station gates above. Keep the article-production output under `src/content/blog/<slug>.md`, update `docs/CONTENT_CALENDAR.md` for status/blockers, and leave all changes uncommitted.
