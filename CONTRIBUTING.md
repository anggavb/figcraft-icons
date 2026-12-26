# Contributing to `figcraft-icons`

Thanks for your interest in improving `figcraft-icons`! Focused bug fixes, Figma/FigCraft workflow refinements, Iconify reference updates, and translation improvements are welcome.

## Guiding principles

- Keep changes focused on one clear problem and avoid unnecessary complexity or external runtime dependencies.
- Preserve the skill's core gates: ask the user before fetching when no icon set reference exists, recommend only Iconify-supported icon sets, validate fetched SVGs before importing, and keep all icons in one family per document.
- Keep documentation translations aligned: when updating `README.md`, also update `README.zh-ID.md`, or note clearly in your pull request if a translation update is pending.

## Reporting issues

Open an issue at [GitHub Issues](https://github.com/anggavb/figcraft-icons/issues) with a concise summary:

- **Bug report:** host tool (Figma or FigCraft/ArtCraft), version/commit, Iconify prefix/query, actual behavior, expected behavior, and minimal sanitized reproduction steps.
- **Documentation or feature suggestion:** relevant section/file, the problem or gap, and the desired outcome.

Use one issue per underlying problem. Do not report security vulnerabilities in public issues — see [SECURITY.md](./SECURITY.md).

## Pull requests

Every pull request must have a human owner responsible for reviewing the final diff and all verification claims (including AI-assisted edits).

Before requesting review:

- Verify all documented Iconify endpoints, Figma/FigCraft command names, and SVG validation steps remain accurate.
- Check that all relative links, code blocks, and YAML frontmatter in `SKILL.md` resolve cleanly.
- Confirm both Figma and FigCraft (ArtCraft) guidance stays accurate and clearly scoped.
- Remove secrets, private design links, tokens, or unrelated local paths from examples and logs.
- Keep the diff minimal and easy to review.
