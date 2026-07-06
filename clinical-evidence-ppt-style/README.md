# Clinical Evidence PPT Style

A Codex skill for creating or revising clinical, medical, scientific, and technical evidence-driven PPTs in a sober research-briefing style.

This skill captures a preferred PPT style built around manually cropped original evidence screenshots, concise explanation, and clear conclusions. When evidence is not yet cropped, the skill instructs Codex to produce a manual crop brief instead of editing the image itself.

## When To Use

Use this skill when a deck needs to prove a claim from papers, product manuals, clinical evidence, source tables, or mechanism diagrams.

Typical triggers:

```text
Use $clinical-evidence-ppt-style to make this clinical evidence PPT.
Create a medical research PPT in the quote-screenshot style.
Revise this technical PPT so each slide explains the evidence before the conclusion.
```

## Style Pattern

Each evidence page should follow:

```text
Title -> source quote / screenshot -> image explanation -> inference -> red conclusion
```

Core rules:

- White background, black text, thin gray dividers.
- Manually cropped source screenshots are the main evidence.
- Red is reserved for user-supplied source red boxes, key inference phrases, and final conclusions.
- Use plain research-report layouts, not decorative templates.
- Keep source footers small and unobtrusive.
- Use native editable PowerPoint tables for final comparison pages whenever possible.
- If source screenshots still need trimming or red boxes, Codex should identify the exact quote/table/figure region and wait for the user to crop it.

## Included References

- `references/page-recipes.md`: page patterns for opening, mechanism, table, support, and final boundary slides.
- `references/manual-crop-brief.md`: handoff format for telling the user exactly which source sentence/table/figure region to crop manually.
- `references/native-table-rules.md`: rules for native editable PowerPoint tables.
- `references/style-reference.md`: user-provided visual reference pages.
- `assets/`: four reference images showing the target style.

## Install

Copy this folder into your Codex skills directory.

Windows:

```text
C:\Users\<your-username>\.codex\skills\clinical-evidence-ppt-style
```

macOS / Linux:

```text
~/.codex/skills/clinical-evidence-ppt-style
```

Restart Codex or open a new thread after installation.

## Notes

This is a style and workflow skill. It does not collect evidence by itself. For evidence preparation, pair it with a source-collection skill such as `ppt-evidence-prep`.
