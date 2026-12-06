# AGENTS.md

## Scope

These instructions apply to every Markdown document in this repository, including files in subdirectories and archived documents. They also apply to this file.

## Mathematical notation

All mathematical expressions MUST use GitHub-flavored Markdown math delimiters:

- **Inline mathematics MUST use** a single dollar sign on each side: `$...$`.
  - Example: `The energy is $E = mc^2$.`
- **Display mathematics MUST use** double dollar signs on their own lines, with a blank line before and after the math block:
  ```markdown
  $$
  \sum_{i=1}^{n} i = \frac{n(n+1)}{2}
  $$
  ```

The following alternatives are prohibited:

- Parenthesized delimiters: `\\(...\\)`.
- Bracketed display delimiters: `\\[...\\]`.
- Dollar signs inside backticks as a substitute for math delimiters, such as `$...$`.
- Fenced math blocks such as `\`\`\`math`.

## Authoring requirements

- Use the single-dollar and double-dollar forms consistently; do not mix math delimiter conventions.
- Keep display equations on separate lines. Do not place prose on the delimiter lines.
- Leave blank lines around display equations so Markdown parsers recognize them as standalone blocks.
- Escape a literal dollar sign inside a mathematical expression as `\\$`.
- When a dollar sign is intended as ordinary text outside a math expression, format or escape it so it cannot be mistaken for a math delimiter.
- Preserve the mathematical meaning when changing notation. Do not alter equations, assumptions, definitions, or surrounding technical claims merely to satisfy this formatting rule.
- Define symbols close to their first use, use consistent subscripts and operators, and distinguish mathematical variables from literal identifiers using code formatting.
- Keep units attached to quantities and state assumptions needed to interpret an equation.
- When editing an existing document, convert non-conforming mathematical delimiters to the required dollar-sign form where practical.

## Validation

Before finishing a Markdown change, check the edited content for prohibited delimiters and malformed dollar-sign pairs. Confirm that every inline expression uses `$...$` and every display expression uses a standalone `$$` block.
