# Academic Translation Conventions

Detailed guidance to apply while translating. Read this before starting a translation.

## Table of contents
1. The glossary method
2. Register and style
3. Handling citations, quotes, and apparatus
4. Special content (Latin/Greek, math, figures)
5. Common pitfalls
6. Pre-delivery checklist

---

## 1. The glossary method

Terminology drift is the #1 failure mode of long-document translation. Prevent it:

1. **Extract before translating.** Sweep the whole paper and list every term that (a) recurs, (b) is technical/domain-specific, or (c) has a contested or non-obvious rendering. Include proper names of people, schools, works, and places.
2. **Fix one rendering per term.** Record it in the glossary (`assets/glossary-template.csv`: `source, target, notes`). If a term is genuinely polysemous in the source, note the disambiguation rule (e.g. "*stuprum* = 非法性关系; when contrasted with *adulterium*, render as 通奸以外的不法性行为").
3. **Reuse mechanically.** During translation, every glossary term gets its fixed rendering. If you discover a better rendering mid-way, change it **everywhere**, not just going forward.
4. **Surface the glossary** to the user for confirmation in specialized domains (law, classics, medicine, theology, formal math). A wrong term choice repeated 40 times is expensive to fix later.

## 2. Register and style

- **Match the source's register.** Academic prose is formal but not stilted. Translate into fluent scholarly target-language prose — not word-for-word calque, not loose paraphrase.
- **Preserve hedging and modality.** "suggests", "may indicate", "arguably", "it is tempting to" carry the author's epistemic stance. Do not upgrade a hedge into a claim or vice versa.
- **Keep argument connectives.** However / nevertheless / by contrast / thus / it follows that structure the argument — render them faithfully so the logical skeleton survives.
- **Sentence splitting is allowed.** Long Latinate/German academic sentences can be split for target-language readability, as long as no propositional content is lost or reordered in a misleading way.
- **Author's voice over translator's taste.** Do not "improve", soften, or strengthen the author's claims. Translate what is written.

## 3. Handling citations, quotes, and apparatus

- **In-text citations** `(Smith 1981: 34)` stay verbatim, in place.
- **Block quotations** from primary sources: translate the quotation into the target language, but keep the original in a footnote or parenthetically if it is being analyzed for its exact wording (common in philology, law, close reading). When in doubt for a source-critical paper, keep the original AND give the translation.
- **Footnotes/endnotes**: translate the prose, keep the citations and numbering. Preserve the note markers' positions in the body.
- **Bibliography / references section**: by default do NOT translate entries (author, title, publisher stay in original). Only translate if the user explicitly wants an annotated/translated bibliography.
- **Figure/table captions**: translate the caption text; keep the label ("Figure 3", "Table 2") and any data verbatim.

## 4. Special content

- **Latin / Greek / other-language terms embedded in the text**: on first use give `译文（original）`; keep italics if the source italicizes. Do not silently drop the original for terms that are objects of study.
- **Untranslatable technical terms**: give the best rendering + original in parentheses on first use; consider a glossary note.
- **Mathematics**: symbols, equations, variable names stay verbatim. Translate only the connecting prose ("where x denotes…" → "其中 x 表示…").
- **Code / algorithms**: keep verbatim; translate comments only if asked.
- **Dates, units, currency**: keep as in source unless the user asks for localization.

## 5. Common pitfalls

- Translating page-by-page and losing a term's established rendering → read whole first, keep the glossary.
- Dropping a footnote marker or citation → they must survive 1:1.
- "Helpfully" resolving the author's ambiguity → preserve the ambiguity.
- Rendering a technical term with an everyday word (e.g. legal *pudicitia* as generic 贞洁 without noting the legal sense) → note the domain sense.
- Silently guessing through bad OCR → mark `[原文不清]` instead.
- Over-domesticating idioms so the scholarly precision is lost.

## 6. Pre-delivery checklist

Before handing over, verify:

- [ ] Every recurring term matches the glossary; no drift.
- [ ] All in-text citations preserved and correctly placed.
- [ ] All footnote/endnote markers and their numbering intact.
- [ ] Figure/table references and captions handled; labels verbatim.
- [ ] Key technical terms carry the original on first occurrence.
- [ ] Latin/Greek/other embedded terms preserved where they are objects of study.
- [ ] Math/notation verbatim; only surrounding prose translated.
- [ ] No invented content; illegible spots flagged `[原文不清]`.
- [ ] Register and hedging match the source.
- [ ] Output format matches what the user asked for (default: bilingual Word).
