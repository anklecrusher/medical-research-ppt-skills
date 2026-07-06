# Medical Research PPT Skills

This repository combines two Codex skills for making evidence-driven medical, clinical, scientific, and technical research presentations.

The intended workflow is:

1. Use `ppt-evidence-prep` to collect and structure evidence before slide creation.
2. Use `clinical-evidence-ppt-style` to turn the prepared evidence into a readable, editable, evidence-linked PowerPoint deck.

The two skills can be used independently, but they are designed to work together for literature review, product evidence, clinical mechanism, regulatory evidence, and medical research PPT tasks.

## Included Skills

### `ppt-evidence-prep`

Purpose: prepare the evidence package before making slides.

Main inputs:

- User research topic, thesis, question, or target conclusion.
- Existing notes, Markdown files, PDFs, manuals, patents, webpages, screenshots, or prior PPTs.
- Source preferences and slide count/scope.
- Existing folders such as `references/`, `images/`, and `raw_images/`.

Main outputs:

- Evidence matrix.
- Source and quote library.
- Slide-by-slide PPT outline.
- Manual crop brief for user-cropped source evidence.
- Image usage manifest marking whether each asset is direct-to-slide, manual-crop-needed, redraw-reference, backup, or do-not-use.
- Meaningful source short names and traceable access links.

### `clinical-evidence-ppt-style`

Purpose: build or revise the actual evidence-driven PPT.

Main inputs:

- Evidence package from `ppt-evidence-prep`.
- User-provided cropped evidence screenshots.
- Redraw requirements for mechanisms, workflows, logic diagrams, or comparison tables.
- Existing PPTX or desired output path.
- Style constraints such as white background, sparse dark-red emphasis, Chinese/English font rules, and editable output requirements.

Main outputs:

- Editable `.pptx` file.
- Slides with claim, source evidence, image explanation, reasoning, conclusion, and source footer.
- Editable text, tables, and diagrams when feasible.
- Built-in PPT cleanup for fonts, sizes, alignment, proofing language, and distracting red spelling waves.

## Recommended Workflow

1. Read the project materials and clarify the core claim.
2. Build an evidence matrix.
3. Localize sources into `references/`.
4. Prepare image and crop instructions.
5. Let the user crop/highlight key source evidence when needed.
6. Draft the deck with evidence-first layouts.
7. Redraw logic/mechanism/process diagrams as editable PowerPoint shapes.
8. Apply clinical evidence PPT styling.
9. Clean up typography, proofing behavior, source footers, and editability.
10. Export previews and validate readability.

## Design Principles

- Evidence appears in the slide body, not only in a reference list.
- Each slide should make one clear claim.
- Each claim should map to a source, page/section, figure/table, or quote.
- Each visual should have a reason to appear.
- Dense source pages should become user crop briefs before final PPT production.
- Screenshots preserve source fidelity; logic diagrams and mechanisms should usually be editable redraws.
- Chinese narrative text should avoid unnecessary Chinese-English mixing.
- Chinese font should be Microsoft YaHei; Western font should be Times New Roman.
- Body text should normally be 16-20 pt and not below 14 pt except restrained footers.

## Repository Layout

```text
medical-research-ppt-skills/
  ppt-evidence-prep/
    SKILL.md
    agents/
  clinical-evidence-ppt-style/
    SKILL.md
    agents/
    assets/
    references/
  docs/
    README.ppt-evidence-prep.md
    README.clinical-evidence-ppt-style.md
```

## Source Repositories

This combined repository was created from:

- `anklecrusher/ppt-evidence-prep`
- `anklecrusher/clinical-evidence-ppt-style`
