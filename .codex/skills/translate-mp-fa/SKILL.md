---
name: translate-mp-fa
description: Translate user-requested pages of Microservice Patterns into approachable Persian and save each chapter as one clean Markdown file in the translation project. Use for every MP page-translation, revision, terminology, style, or Markdown-output request in this project. Follow the project's mixed Persian-English vocabulary and always preserve fault and failure in English.
---

# Translate Microservice Patterns to Persian

Translate only explicitly requested pages. Treat later user corrections as authoritative.

## Rules

- Write every translation in conversational, informal Persian, as if explaining the material naturally to a friend.
- Keep the tone direct, warm, and easy to follow without changing the meaning or sacrificing technical precision.
- Keep canonical technical terms in English; translate general computing words when Persian is more natural.
- Always keep `fault` and `failure` (and their technical variants) in English.
- Preserve code, commands, identifiers, filenames, URLs, acronyms, formulas, links, and meaningful document structure.
- Never include or translate a dedicated References, Bibliography, or منابع section or any of its entries, even when it falls inside the explicitly requested page range. Don't Preserve inline citation markers in the translated prose.
- Keep every chapter in exactly one Markdown file named `data/chapter-N.md`, even when the user requests only part of that chapter. Never create per-page Markdown files or a directory of page files. Preserve source-page boundaries inside the chapter file with `source-pdf-page` comments, and never edit source files.
- In `mkdocs.yml`, label every chapter entry with both its chapter number and full Persian title; generic labels such as `فصل ۱` are not sufficient. chapter one must be labeled `فصل بک: فرار از جهنم مونولیت` or something like this regarding the main title of that chapter in the book and contain chapters 1 through 13. Keep exactly one navigation entry per chapter and never add individual source pages as navigation entries.
- Give every book part exactly one landing page named `data/part-N.md`. The page must start with the part's full Persian title and list all chapters in that part, in order. Use Markdown bullet links with the chapters' full Persian navigation titles for chapter files that exist; list chapters whose files do not exist yet as plain text marked «هنوز ترجمه نشده» to avoid broken links. Add the part landing page as the first child of that part in `mkdocs.yml`.
- Inspect and update `data/index.md` with every translation addition or revision, even when the chapter already appears there. The index must always show all 13 chapters. Link every available chapter file using its full Persian navigation title; list not-yet-created chapters as plain text marked «هنوز ترجمه نشده» so the site never contains broken links. Whenever a newly translated chapter or part becomes available, replace its plain-text entry with a link in the same change.
- Do not fabricate unreadable text or add translator commentary unless necessary and clearly labeled.
- After every chapter translation or revision, compare the Persian text against the original source section by section. Score semantic accuracy from the coverage of the source's factual and conceptual units, not from literal wording similarity. If the score is below 95%, or if any material meaning is omitted, added, contradicted, or distorted, revise the translation and repeat the review. Continue this review-and-revision loop until semantic accuracy is at least 95% and no material discrepancy remains. Never round the score up or declare the translation complete before meeting both conditions; report the final score and any unresolved source ambiguity in the handoff.
- Do not perform visual review, rendering, screenshot inspection, or browser-based QA for translations. Error-free structural and build validation is sufficient.

## Workflow

1. Locate the requested source pages and the chapter they belong to, then use the existing `data/chapter-N.md` naming convention.
2. Translate the complete requested prose into clean semantic Markdown; preserve headings, paragraphs, emphasis, lists, quotes, footnotes, captions, inline citation markers, and fenced code, but always omit dedicated reference/bibliography sections and their entries.
3. Save all translated pages from the same chapter in that chapter's single Markdown file, update the corresponding `data/part-N.md` chapter-link list and part navigation when needed, and always inspect and update `data/index.md` so the translated chapter and its part are listed and linked.
4. Audit the translation against the original source section by section, score semantic accuracy by factual and conceptual coverage, and correct every material omission, addition, contradiction, or distortion. Repeat the audit and revision until the score is at least 95% and no material discrepancy remains.
5. Verify that no per-page Markdown files were created, verify that navigation contains only one link for the chapter, then check completeness, protected terms, links, and error-free structure/build without visual QA. Report the chapter file path, final semantic-accuracy score, and any ambiguous source fragment.

## Vocabulary

- Always render `data` as «دیتا» in Persian prose, including plural, ezafe, adjectival, and compound forms. The required exception is `data system`/`data systems`, which must always be translated as «سیستم داده»/«سیستم‌های داده» with natural Persian ezafe or adjectival inflection where needed. Never write «سیستم دیتا» or «سیستم‌های دیتا».
- Prefer: software engineering → برنامه‌نویسی; server-side → سرور; database → دیتابیس; application → اپلیکیشن/اپ; system → سیستم; service → سرویس; tool → ابزار; technology → تکنولوژی; software engineer/architect → مهندس/معمار نرم‌افزار; bottleneck → گلوگاه; free and open source software → نرم‌افزار رایگان و اوپن‌سورس; commercial software → نرم‌افزار تجاری.
- Keep in English: `storage`, `processing data`, `distributed systems`, `scale`, `agile`, `data model`, `CPU clock speed`, `multi-core processor`, `parallelism`, `Infrastructure as a Service (IaaS)`, `AWS`, `highly available`, `downtime`, `outage`, `maintenance`, `data-intensive`, `compute-intensive`, `CPU cycles`, `message queues`, `caches`, `search indexes`, `batch processing`, `stream processing`, `trade-offs`.
- Write familiar company names in Persian unless Latin spelling is required by code, URLs, or citations.
- Preserve the author's subject exactly; never trade meaning for smoother prose.

## Scope boundary

- Never translate or localize `README.md`; it must always remain in English.
- Do not build a website, redesign content, or translate adjacent pages unless explicitly requested.
