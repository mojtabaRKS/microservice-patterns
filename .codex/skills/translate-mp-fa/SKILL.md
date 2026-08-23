---
name: translate-mp-fa
description: Translate user-requested pages, chapters, or sections of Microservice Patterns into complete, approachable Persian Markdown while preserving source structure and every image. Use for every MP translation, revision, terminology, style, image-restoration, or Markdown-output request in this project. Follow the project's mixed Persian-English vocabulary, always preserve fault and failure in English, and remove citations and bibliography material.
---

# Translate Microservice Patterns to Persian

Translate exactly the scope the user selects. Treat later corrections and the project glossary or style guide as authoritative.

## Non-negotiable coverage

- Translate every item in the selected scope: titles, headings, prose, examples, lists, tables, quotes, epigraphs, sidebars, callouts, captions, labels represented as source text, explanatory footnotes/endnotes, and appendices.
- Do not summarize, condense, silently combine paragraphs, or omit material because it looks repetitive, decorative, obvious, or difficult to extract.
- Preserve meaning, qualifications, negation, uncertainty, examples, ordering, cross-references, and the author's subject. Do not add translator commentary unless an ambiguity must be reported.
- Preserve code, commands, identifiers, filenames, URLs, formulas, link destinations, and meaningful Markdown structure. Translate surrounding explanations and human-language labels when safe; never “translate” executable syntax.
- Work only on the requested scope and never edit the source artifact.

## Citations: remove them completely

- Omit dedicated `References`, `Bibliography`, `Works Cited`, or equivalent sections and every entry in them, even when they fall inside the requested range.
- Remove inline citation markers from prose, including numeric forms such as `[12]`, `[3, 7]`, and `[4–6]`, and author–date forms such as `(Smith, 2020)` when they function only as citations.
- Remove footnote/endnote markers and definitions that contain only bibliographic citations.
- If a note contains substantive explanation as well as a citation, preserve and translate the explanation but remove its citation-only content.
- Do not mistake Markdown links, code indexing, mathematical brackets, ordinary parenthetical prose, figure/table cross-references, or explanatory footnotes for citations.
- Preserve meaningful attribution in the sentence; remove only the citation apparatus.

## Images: zero omissions

- Before translating or revising, inventory every visual occurrence in the selected source range, page by page and in order. Include figures, diagrams, charts, photos, screenshots, illustrations, maps, and decorative images. Repeated visuals count as repeated occurrences.
- Extract or copy every source visual without regenerating, redrawing, or replacing it. Prefer the original embedded asset; if the visual is vector/composite and cannot be extracted intact, use a faithful crop/render from the source page.
- Insert every visual at the corresponding position in the translated Markdown. Translate its caption and any separately extractable surrounding labels. Keep text baked into the original image unchanged unless the user explicitly requests localized image editing.
- Store chapter visuals under `data/images/chapter-N/` using stable names such as `figure-N-M.ext`. Preserve the project's existing image naming and directory convention when one already exists.
- Never skip an image because it has no caption, appears decorative, is low-resolution, repeats elsewhere, or is difficult to extract. If faithful recovery is impossible, stop and report the exact PDF page and visual instead of silently continuing.

## Language and terminology

- Write in conversational, informal Persian that reads like a knowledgeable friend explaining the book, while retaining technical precision and the author's tone.
- Inspect existing translated chapters, this vocabulary, and user corrections before choosing terminology. Keep established project vocabulary consistent across chapters.
- Keep canonical technical terms in English when Persian would be less precise or conflict with project usage. Preserve acronyms according to the source and project conventions.
- Use Persian punctuation and natural sentence structure; do not make the translation stilted merely to mirror source word order.
- Never invent unreadable or missing text. Mark the fragment as ambiguous in the handoff with its source PDF page.
- Always keep `fault` and `failure`, including their technical variants, in English.
- Always render `data` as «دیتا» in Persian prose, including plural, ezafe, adjectival, and compound forms. The required exception is `data system`/`data systems`, which must always be «سیستم داده»/«سیستم‌های داده». Never write «سیستم دیتا» or «سیستم‌های دیتا».
- Prefer: software engineering → برنامه‌نویسی; server-side → سرور; database → دیتابیس; application → اپلیکیشن/اپ; system → سیستم; service → سرویس; tool → ابزار; technology → تکنولوژی; software engineer/architect → مهندس/معمار نرم‌افزار; bottleneck → گلوگاه; free and open source software → نرم‌افزار رایگان و اوپن‌سورس; commercial software → نرم‌افزار تجاری.
- Keep in English: `storage`, `processing data`, `distributed systems`, `scale`, `agile`, `data model`, `CPU clock speed`, `multi-core processor`, `parallelism`, `Infrastructure as a Service (IaaS)`, `AWS`, `highly available`, `downtime`, `outage`, `maintenance`, `data-intensive`, `compute-intensive`, `CPU cycles`, `message queues`, `caches`, `search indexes`, `batch processing`, `stream processing`, `trade-offs`.
- Write familiar company names in Persian unless Latin spelling is required by code, URLs, or citations.

## Output conventions

- Keep every chapter in exactly one Markdown file named `data/chapter-N.md`, including partial additions. Never create per-page Markdown files or a directory of page files.
- Preserve every source-page boundary with `<!-- source-pdf-page: N -->` comments in the chapter file.
- Give every book part exactly one landing page named `data/part-N.md`. It must start with the part's full Persian title and list all chapters in order. Link existing chapter files with their full Persian navigation titles; mark missing chapters «هنوز ترجمه نشده» without broken links.
- In `mkdocs.yml`, use exactly one navigation entry per chapter, label it with the chapter number and full Persian title, and place each `data/part-N.md` as the first child of its part. Never add individual source pages as navigation entries.
- Inspect and update `data/index.md` after every translation addition or revision. It must show all 13 chapters, linking available files with full Persian titles and marking unavailable chapters «هنوز ترجمه نشده».
- Preserve existing files and user changes. Never translate or localize `README.md`; it must remain in English.
- Do not build or redesign a separate website and do not translate adjacent pages unless explicitly requested. Running the existing MkDocs build for validation is required and is not considered building a new website.

## Workflow and acceptance checks

1. Resolve the exact source artifact and selected page/chapter/section boundaries. Inspect the destination's style, vocabulary, page markers, navigation, and image convention.
2. Build a page-by-page checklist of headings, paragraphs, structural elements, and every visual occurrence. Identify citation-only material separately.
3. Translate in source order, preserve page boundaries, insert all visuals at matching locations, and remove citation apparatus under the rules above.
4. Compare the completed output back to every selected source page. Verify that no prose block, heading, example, note, table, caption, or image occurrence is missing, combined, or summarized.
5. Audit semantic accuracy section by section. Score it from coverage of the source's factual and conceptual units, not literal wording similarity. If below 95%, or if any material meaning is omitted, added, contradicted, or distorted, revise and repeat until accuracy is at least 95% and no material discrepancy remains.
6. Verify mechanically where possible: source-page markers are continuous; source and output visual inventories match; every image path exists; code fences and links are valid; citation markers and bibliography headings are absent; no per-page Markdown files exist; navigation has one entry per chapter; and the strict MkDocs build passes.
7. Render or otherwise visually inspect restored/cropped visuals when their fidelity, boundaries, legibility, or placement could be wrong. Do not claim completeness without page-by-page comparison and image-inventory verification.
8. Report the output path, translated scope, visual count as `included/source`, final semantic-accuracy score when translation text changed, validation performed, and every unreadable or ambiguous fragment.

## Scope boundary

- Never edit `sources/source.pdf` or any other source artifact.
- Never expand beyond the user's requested scope.
