<div align="center">

<h1>figcraft-icons</h1>

<p><strong>Source consistent Iconify vector icons and apply them cleanly in Figma and FigCraft (ArtCraft).</strong></p>

<p>An Agent Skill that searches, validates, imports, normalizes, and componentizes real Iconify icon sets as editable vectors — eliminating hand-drawn glyphs and inconsistent Unicode/emoji symbols.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="MIT license" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#supported-design-tools"><img src="https://img.shields.io/badge/hosts-Figma%20%26%20FigCraft-0f766e?style=flat-square" alt="Supports Figma and FigCraft (ArtCraft)" /></a>
  <a href="#how-it-works"><img src="https://img.shields.io/badge/source-Iconify%20API-1769aa?style=flat-square" alt="Powered by Iconify API" /></a>
</p>

<p>
  <sub><strong>English</strong> · <a href="./README.zh-ID.md">Bahasa Indonesia</a></sub>
</p>

</div>

---

`figcraft-icons` replaces fragile placeholder shapes and OS-dependent emoji/Unicode glyphs (`×`, `✓`, `⚠`, `⛔`, `🔒`) with verified, editable vector icons from **Iconify**. It works with both **Figma** and **FigCraft (ArtCraft)**, bundles its own API and host workflow reference, and enforces a strict icon-set selection gate whenever a design does not yet specify an icon library.

## Prerequisites

> [!IMPORTANT]
> **An Iconify-supported icon set must be agreed upon before any icon is fetched or imported.**

- Access to your target design file in **Figma** (via MCP, plugin, or SVG import) or **FigCraft (ArtCraft)** (via FigCraft MCP).
- Outbound network access to `https://api.iconify.design` (with `curl` or an equivalent HTTP client) to search and fetch validated SVGs.
- If neither your prompt nor the design file names an icon set, the skill **pauses and asks which Iconify-supported family you want to use**, recommending cohesive options matched to your design's style.

## Supported design tools

| Design tool | How the skill integrates |
| --- | --- |
| **FigCraft (ArtCraft)** | Imports validated SVGs via `file.import` (base64 `data` + `name`), batches imports in one undo step, normalizes `Icon/*` components with `component.createMultiple`, wires `Show Icon` / `Icon` instance-swap properties, and inspects frames via screenshots. |
| **Figma** | Imports validated SVGs onto your `Components` / `Icons` page (via Figma MCP, plugin, or SVG import), normalizes `24×24` scale-constrained frames, creates `Icon/*` components, binds `Show Icon` / `Icon` properties, and verifies frames visually. |

## What it produces

| Deliverable | Description |
| --- | --- |
| **Validated SVG icon sheet** | Verified Iconify SVGs (`>= 100 bytes` with real vector geometry) staged for design import and optional reuse in code (for example Slint, React, Flutter). |
| **`Icon/*` component library** | Normalized `24×24` vector components (`Icon/X`, `Icon/Check`, `Icon/AlertTriangle`, `Icon/Settings`, etc.) from a single Iconify family with uniform stroke weight and clean layer names (`Glyph`, `Stroke`, or `Fill`). |
| **Updated UI & component slots** | Replaced Unicode/emoji glyphs plus optional `Show Icon` (`boolean`) and `Icon` (`instanceSwap`) slots on buttons, transparent `Content` wrappers on alert banners, and properly aligned shortcut menu rows. |
| **Coverage & license report** | Summary of the chosen Iconify set and SPDX license (for example `ISC`, `MIT`, `Apache-2.0`), component/instance counts, intentional text exceptions, and visual screenshot verification notes. |

## Get started

### Option 1 — Project / workspace install

```bash
npx skills add anggavb/figcraft-icons
```

### Option 2 — Global install

```bash
npx skills add anggavb/figcraft-icons -g
```

Restart or refresh your agent session if required so the newly installed skill is discovered.

## Usage

```text
Update all placeholder and Unicode icons in our FigCraft file using Lucide icons via figcraft-icons.
```

```text
Audit our Figma dashboard screens and replace emoji symbols with a cohesive Iconify icon set. Ask me first if no icon style is specified.
```

```text
Add leading toolbar and context menu icons to docs/app.figcraft using figcraft-icons and keep everything inside one component library.
```

If you do not name an icon family up front, the agent will suggest 3–4 Iconify-supported sets (such as `lucide`, `tabler`, `ph`, or `material-symbols`) with their visual style and license, and wait for your choice before downloading anything.

## How it works

1. **Audit the target file** — Inspect pages, existing components, raw Unicode/emoji glyphs, and candidate button or menu slots in Figma or FigCraft (ArtCraft).
2. **Confirm the Iconify set** — Use the existing/requested Iconify-supported family, or ask the user to choose one if no reference exists.
3. **Search, fetch, and validate** — Query the Iconify API first (never guess icon names), download SVGs on a uniform grid, and verify byte size plus real vector geometry.
4. **Import and componentize** — Import into Figma or FigCraft, normalize names (`Icon/<PascalName>`), stroke weight, and default color, and convert every icon into a reusable component.
5. **Apply instances** — Swap placeholders and add leading icons via linked instances with semantic colors, transparent wrapper frames, and proper shortcut-row alignment.
6. **Verify and save** — Inspect screenshots of key frames, confirm zero empty icon frames, save where permitted (or ask you to press `Ctrl+S` in FigCraft when restricted by `agent_folders`), and report license attribution.

## Scope and boundaries

| Allowed | Not allowed |
| --- | --- |
| Sourcing verified vector icons from one Iconify-supported set | Guessing icon names or silently mixing multiple icon families |
| Importing, normalizing, componentizing, and recoloring icons in Figma and FigCraft (ArtCraft) | Drawing ad-hoc hand-coded vector approximations when Iconify is unreachable |
| Adding icons to buttons, banners, checkboxes, headers, and menus | Converting inline prose/delta typography (such as `255 → 175 GiB`) without being asked |
| Reporting license metadata and staging SVGs for reuse | Bypassing FigCraft `agent_folders` confinement, Figma permissions, or fabricating network results |

## Repository structure

```text
figcraft-icons/
├── SKILL.md                                    # Agent Skill instructions and gates
├── references/
│   └── iconify-and-host-workflows.md           # Bundled Iconify API, Figma & FigCraft guide
├── README.md                                   # English documentation (primary)
├── README.zh-ID.md                             # Indonesian documentation
├── CODE_OF_CONDUCT.md                          # Community standards
├── CONTRIBUTING.md                             # Contribution guidelines
├── SECURITY.md                                 # Security policy and threat boundaries
└── LICENSE                                     # MIT license
```

## Validation checklist

- Icon family is explicitly confirmed and supported on Iconify before any download starts.
- Every icon name comes directly from Iconify API search results (`prefix:name`).
- Every SVG is `>= 100 bytes` and contains real vector elements (`<path`, `<circle`, `<rect`, `<line`, `<polyline`, or `<polygon`).
- Zero empty icon frames exist in the Figma or FigCraft document tree.
- Representative screenshots confirm stroke consistency, transparent wrapper fills, contrast, and alignment.
- Chosen icon set and SPDX license are reported for attribution.

## Support and contributing

[Report a bug or suggest an improvement](https://github.com/anggavb/figcraft-icons/issues) · [Contributing guide](./CONTRIBUTING.md) · [Code of conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md)

## License

`figcraft-icons` is [MIT licensed](./LICENSE). Imported icon sets retain their own upstream licenses (for example `ISC` for Lucide, `MIT` for Tabler and Phosphor, `Apache-2.0` for Material Symbols).
