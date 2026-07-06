# PPT Evidence Prep

A Codex Skill for preparing evidence packages before making concise, citation-heavy PPTs.

It helps Codex collect papers, manuals, patents, news, and other sources; extract original quotes; save screenshots or figures; and write a slide outline where every conclusion is paired with direct evidence.

## What It Produces

- `images/` with PPT-ready screenshots, page captures, figures, or tables.
- `<topic>PPT大纲.md` with slide-by-slide conclusions, quotes, image filenames, and citation guidance.
- `<topic>引用原文.md` with source excerpts, page or section locations, and notes on what each quote proves.

## When To Use

Use this before asking Codex to make a PPT, especially when the presentation must prove a technical, clinical, legal, market, or product claim with strong sources.

Example:

```text
Use $ppt-evidence-prep to prepare evidence for a 4-5 page PPT explaining why adaptive DBS beta sensing cannot simply be sampled intermittently.
```

## Install

Copy the `ppt-evidence-prep` folder into your Codex skills directory.

Windows:

```text
C:\Users\<your-username>\.codex\skills\ppt-evidence-prep
```

macOS / Linux:

```text
~/.codex/skills/ppt-evidence-prep
```

Restart Codex or open a new thread after installation.

## Notes

This skill is workflow-only. It does not include private research files, PDFs, screenshots, or source materials.
