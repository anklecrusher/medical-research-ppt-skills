# Native Table Rules

Use native PowerPoint tables for final comparison, boundary, matrix, and decision slides.

## When Native Tables Are Required

Use a native table when:

- The slide compares two or more layers, methods, scenarios, or interpretations.
- The user needs editable PPTX.
- The table is part of the final conclusion.
- The table may be edited later by the user.

Shape-built "fake tables" are acceptable only for one-off visual diagrams, or when the toolchain cannot create native tables and the user accepts that limitation.

## Visual Style

- Header fill: blue-gray, with white bold text.
- Body fills: alternating pale blue-gray and white.
- Grid lines: white or very light gray.
- Text: centered horizontally and vertically.
- Keep each cell to one short phrase or one compact sentence.
- Use red only for decisive negative or boundary wording, such as "不能用间歇抽样替代".

## Implementation Notes

If using `ppt-master`:

- SVG `<rect>` and `<text>` elements will become editable shapes, not a native PowerPoint table.
- Use `ppt-master` for the main slide layout, then post-process the PPTX to replace the simulated table with a native table.

If using `python-pptx`:

- Use `slide.shapes.add_table(rows, cols, x, y, cx, cy)`.
- Set all cell text alignment to center.
- Set vertical anchor to middle.
- Apply fills and borders after inserting text.

If using PowerPoint COM automation:

- Use `Shapes.AddTable`.
- Set `Table.Cell(row, col).Shape.TextFrame.TextRange.Text`.
- Set alignment and fills cell by cell.

## Validation

Before finishing, inspect or report:

- Number of native table shapes in the PPTX.
- Whether the final comparison table is native or shape-based.
- Whether table text is centered.
- Whether any cell text is too long for the cell.
