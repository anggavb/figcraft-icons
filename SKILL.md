---
name: figcraft-icons
description: >-
  Sources consistent, editable vector interface icons from the Iconify API and
  imports, normalizes, componentizes, and visually verifies them inside Figma
  or FigCraft (ArtCraft) documents. Always asks the user to choose an
  Iconify-supported icon set before fetching if no icon reference is provided.
  Use whenever a design file, spec, or UI review calls for interface icons in
  Figma or FigCraft instead of hand-drawn glyphs or raw Unicode/emoji symbols.
---

# FigCraft & Figma Icons

Interface icons are a sourcing problem, not a drawing problem. Hand-built glyphs and raw Unicode/emoji symbols drift in stroke weight, grid, baseline, and OS rendering; a single published icon set fetched through **Iconify** keeps every screen crisp and cohesive across **Figma** and **FigCraft (ArtCraft)**.

Use a dedicated SVG/illustration workflow (not this skill) for mascots, characters, and rich multi-color artwork.

## Bundled Reference

All API commands, set comparisons, host adapters (FigCraft MCP & Figma), and verified pitfalls are bundled inside this skill — no external lookup is required:

- Iconify API & Figma/FigCraft workflow guide: [iconify-and-host-workflows.md](./references/iconify-and-host-workflows.md)

## Hard Rules

1. **Ask before fetching when no icon set reference exists.**
   - Inspect the user prompt, design guidelines, existing components, and project docs first.
   - If **no** icon family or icon reference is specified anywhere, **STOP** before downloading or importing anything and ask the user which **Iconify-supported** icon set they want to use.
   - Recommend 3–4 candidate sets suited to the design's personality (every recommended option **must** be available on Iconify — see [iconify-and-host-workflows.md](./references/iconify-and-host-workflows.md)).
2. **Never guess an icon name.**
   - Always search the Iconify API first (`https://api.iconify.design/search?query=<term>&prefix=<set>&limit=12`) and pick strictly from returned `prefix:name` identifiers.
   - Validate every downloaded SVG before importing: it must be **>= 100 bytes** and contain a real vector element (`<path`, `<circle`, `<rect`, `<line`, `<polyline`, or `<polygon`). Empty or stub responses are misses — search again.
3. **Stay in one icon family per document.**
   - Mixing icon sets (for example `lucide` with `mdi` or emoji packs) causes visible stroke and corner drift.
   - If a single concept is missing in the chosen set, choose the closest sibling in that same set or ask the user before introducing an exception. Report any deliberate exception explicitly.
4. **Respect host access boundaries and licenses.**
   - Report the chosen icon set and its SPDX license (for example `ISC` for `lucide`, `MIT` for `tabler` and `ph`) so the user can maintain attribution.
   - Never bypass **FigCraft** `agent_folders` read/write confinement or **Figma** file permissions. If saving directly to the project path is rejected, inform the user to save manually in the open app (for example `Ctrl+S` in FigCraft).
   - If network access to Iconify is unavailable, report the block and ask the user how to proceed instead of drawing silent approximations.

## Workflow

1. **Audit the target document (Figma or FigCraft):**
   - Inspect existing pages, `Components` library, text styles, color tokens/variables, and UI frames.
   - List every existing icon placeholder, raw Unicode/emoji symbol (`×`, `✓`, `⚠`, `⛔`, `🔒`, etc.), and action button/menu row that benefits from an icon.
   - Distinguish **standalone UI icons** from **inline text typography** (keep arrows like `255 GiB → 175 GiB` or inline check marks inside prose sentences as text unless requested otherwise).
2. **Confirm the Iconify-supported icon set (mandatory gate):**
   - If an icon set is already established in the document or requested by the user (and confirmed supported on Iconify), proceed with it.
   - Otherwise, pause and ask the user to select one **Iconify-supported** family (offering tailored recommendations such as `lucide`, `tabler`, `ph`, or `material-symbols`, along with their license and stroke/fill personality).
3. **Search, fetch, and validate SVGs:**
   - Map every needed concept to an exact `prefix:name` returned by Iconify search.
   - Download each SVG at the base grid size (`height=24` or the chosen set's native grid) using a reliable HTTP client (for example `curl -sL`, see the bundled reference).
   - Validate size (`>= 100 bytes`) and presence of real vector geometry, and save base64-encoded payloads (or SVG files) in a temporary/scratch manifest.
4. **Import into the host and create reusable components:**
   - **FigCraft (ArtCraft):** import via `file.import` with `{ data (base64), name, x, y }` (single call per SVG or grouped in `batch`), normalize frame name to `Icon/<PascalName>`, rename generic children (`Glyph` / `Stroke`), unify stroke/fill weight and default ink color, and run `component.createMultiple` on the `Components` page.
   - **Figma:** import the validated SVGs into the `Components` / `Icons` page (via MCP/plugin/canvas import), normalize `24×24` frame bounds with scale constraints, unify stroke/fill color and weight, and convert each frame to a reusable component (`Icon/<PascalName>`).
   - See [iconify-and-host-workflows.md](./references/iconify-and-host-workflows.md) for host-specific details (including optional `Show Icon` + `Icon` instance-swap properties on button components).
5. **Apply instances across components and screens:**
   - Replace every standalone Unicode/emoji glyph and add requested leading icons using **instances** of `Icon/<Name>` (never raw duplicated vector copies).
   - Recolor strokes (for outline sets) or fills (for solid sets) on instances to match semantic roles (default slate, danger, warning, success, on-accent white).
   - Ensure wrapper auto-layout frames created around text+icon stay transparent (`fills: []`) and keep labels left-aligned beside their icon when a right-aligned shortcut exists.
   - Keep the icon strictly as the glyph inside its parent control; size the parent button/row for the interactive hit area.
6. **Verify visually and save:**
   - Confirm via component list/tree inspection that zero icon frames are empty and all instances link to one single Iconify set.
   - Capture screenshots of representative updated frames (main workspace, component library, context menu/list row, and a modal/alert state) and inspect alignment, clipping, stroke weight, background transparency, and contrast — fix any visual defect spotted.
   - Save the document if permitted by the host; otherwise instruct the user to press `Ctrl+S` in the open app.
   - Finish by reporting: chosen Iconify set & license, total components created & instance counts, what was replaced vs. intentionally left as text, any host-specific save action needed, and where validated SVGs are staged if the user wants to reuse them in code (for example Slint, React, Flutter).
