# Manual Crop Brief

Use this format whenever the source evidence is not already cropped or highlighted. Do not edit the image yourself unless the user explicitly asks.

## Purpose

The agent identifies the evidence target; the user performs the second-pass crop/red-box work; the agent then resumes PPT layout and placement.

## Required Handoff Format

For each needed crop, write:

```markdown
## Slide N: <slide title>

- Claim supported: <one sentence>
- Source file/page/image: <PDF/manual/image filename and page/figure/table if known>
- Crop target: <exact sentence, table row/cell, figure panel, or chart region>
- Original quote to highlight: "<short exact quote if available>"
- Why this target matters: <what this proves for the slide>
- Suggested cropped filename: `pN_descriptive_quote_or_table.png`
- Intended slide placement: <left evidence block / top evidence strip / table main visual / right support quote>
- Notes for manual crop: <keep surrounding context, red-box exact phrase, avoid cutting off row/axis/label, etc.>
```

## Rules

- Prefer exact source wording over paraphrase.
- For tables, identify row labels and column labels, not just "the table".
- For figures, identify panel labels, axes, legend items, or plotted groups.
- If multiple phrases on one source page support different claims, list them as separate crop targets.
- If the source crop is essential to the deck, pause after delivering the crop brief and wait for the user to provide the cropped assets.
- If the user asks for a draft before cropping is complete, use visible placeholders and label them as pending manual crop assets.
