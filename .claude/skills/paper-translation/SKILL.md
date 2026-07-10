---
name: paper-translation
description: "Use this skill whenever the user wants to translate an academic paper, journal article, book chapter, conference proceeding, preprint, or any scholarly text into another language (most often into Chinese). Trigger on requests like '翻译这篇论文', '把这个 PDF 翻成中文', 'translate this paper', '做一份译介', '双语对照', or whenever the user points at a scholarly .pdf/.docx/.md/.tex file and wants it rendered in another language. Also trigger for producing bilingual (原文对照) editions, detailed 译介/summary-translations, or terminology-consistent renderings of dense academic prose. The default deliverable is a bilingual (source + target) Word document unless the user asks otherwise. Do NOT use for casual/short chat-message translation, UI-string localization, or code comment translation."
license: MIT
---

# Academic Paper Translation

Translate scholarly texts with the accuracy, terminology discipline, and formatting conventions that academic work demands. The default output is a **bilingual (source-over-translation) Word document**.

## Workflow

1. **Locate & read the source.** Papers usually arrive as PDF, sometimes .docx, .md, or .tex.
   - PDF → use the `pdf` skill to extract text/tables (and OCR if it's a scan).
   - .docx → use the `docx` skill to read it.
   - Always read the **whole** source before translating so terminology and argument are consistent end-to-end. Never translate a page in isolation and guess at context.

2. **Build a glossary first.** Before translating the body, scan the paper and extract every recurring technical term, key concept, proper name, and cited author into a glossary with a single fixed target-language rendering each. See `references/conventions.md` for how to keep terms consistent. Show the glossary to the user for confirmation when the domain is specialized (law, classics, medicine, math, etc.).

3. **Translate section by section**, following the conventions in `references/conventions.md`. Preserve the argument structure, register, and hedging of academic prose — do not flatten nuance or "improve" the author's claims.

4. **Produce the deliverable** (default = bilingual Word). See "Output formats" below.

5. **Self-check** against the checklist in `references/conventions.md` before delivering.

## Non-negotiable rules

These apply to **every** translation regardless of output format:

- **Terminology consistency.** Once a term is rendered a given way, use that rendering everywhere. Maintain the glossary as you go.
- **Preserve, don't drop.** Keep every in-text citation `(Author Year: page)`, footnote/endnote marker, figure/table reference, equation, and cross-reference exactly where it is. Numbering must stay intact.
- **Keep the source for load-bearing terms.** On first occurrence of a key technical term or an untranslatable word (e.g. Latin/Greek terms, coined jargon), give the translation followed by the original in parentheses — e.g. 通奸（adulterium）. Thereafter the translation alone is fine.
- **Never invent citations or content.** If the source is illegible/garbled (bad OCR), flag the gap with `[原文不清]` rather than guessing.
- **Do not translate** proper nouns that are conventionally left in the original, DOIs, URLs, code, or bibliographic entries' author/title fields unless the user asks for a translated bibliography.
- **Math & notation stay verbatim.** Translate surrounding prose, not the symbols.

## Output formats

### Bilingual Word document (default)

Produce a `.docx` via the `docx` skill with the source and translation interleaved so a reader can check the rendering against the original. Default layout:

- Paragraph-by-paragraph alternation: source paragraph in a muted style (e.g. gray, smaller), immediately followed by its translation in normal body style.
- Preserve heading hierarchy (H1/H2/H3), lists, tables, and footnotes.
- Keep footnotes as real Word footnotes where feasible; keep citation markers inline.
- Front matter: title (bilingual), author(s), original source line, and a short translator's note if the user wants one.

If the user prefers side-by-side columns instead of alternating paragraphs, use a two-column table (left = source, right = translation) — ask which they want if it matters for their use.

### Other formats (on request)

- **详细译介 / detailed summary-translation (Markdown):** abstract → section-by-section rendered translation with light structural signposting → a terminology note listing the glossary. Good for reading notes and blog-style write-ups.
- **纯译文 (translation only):** clean target-language prose, no source interleaving. Still obey all the non-negotiable rules.
- **Plain bilingual Markdown:** same alternation as the Word default but in `.md`, for lightweight sharing or version control.

## Reference files

- `references/conventions.md` — detailed translation conventions, the glossary method, register/style guidance, and a pre-delivery checklist. **Read this before translating.**
- `assets/glossary-template.csv` — starter glossary spreadsheet (source term, target rendering, notes). Copy and fill per project.
