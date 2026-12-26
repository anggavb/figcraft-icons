# Iconify API & Figma / FigCraft Workflow Reference

Everything needed to source Iconify icons and apply them cleanly in **Figma** or **FigCraft (ArtCraft)** without consulting external documentation.

## 1. Curated Iconify-Supported Icon Sets

Always verify the chosen prefix still exists via `https://api.iconify.design/search?query=settings&prefix=<prefix>&limit=3` before building an icon sheet.

| Visual personality | Iconify prefix | Style & grid | License (verify current repo) | Best fit |
| --- | --- | --- | --- | --- |
| Clean, friendly, rounded outline | `lucide` | 24×24, stroke 2px, round caps/joins | `ISC` | Desktop apps, developer tools, modern SaaS |
| Sharp, broad coverage outline | `tabler` | 24×24, stroke 2px, round caps/joins | `MIT` | Apps needing rare technical/storage icons |
| Multi-weight expressive family | `ph` | 256×256 viewBox (thin/light/regular/bold/fill/duotone) | `MIT` | Brands wanting outline inactive + fill active |
| Solid / Material UI | `material-symbols` | 24×24 variable/outline/filled | `Apache-2.0` | Android, cross-platform enterprise UI |
| Dense utility / legacy solid | `mdi` | 24×24 filled paths | `Apache-2.0` | Dashboards, admin consoles |

When the user has **no icon reference yet**, recommend 3–4 rows from this table tailored to the product's tone and explicitly ask which Iconify-supported set they prefer (plus outline vs. filled if the set supports both).

## 2. Searching, Fetching, and Validating via Iconify API

### Search first (never guess names)

```bash
curl -s "https://api.iconify.design/search?query=refresh&prefix=lucide&limit=8"
```

The JSON response includes:
- `icons`: array of valid `prefix:name` strings (pick **only** from this list).
- `collections.<prefix>.license`: SPDX license metadata (`ISC`, `MIT`, `Apache-2.0`, etc.) for attribution.

### Fetch SVG at target grid size

```bash
curl -sL "https://api.iconify.design/lucide/refresh-cw.svg?height=24" -o refresh-cw.svg
```

Useful query parameters:
- `height=24` or `width=24` — request on a consistent square box.
- `color=%23334155` — optional flat color before import (or recolor inside Figma/FigCraft after import).

### Mandatory validation before importing

Check every fetched file:
1. Byte length is **>= 100 bytes** (a missed name often returns an empty body or tiny stub).
2. Body contains `<svg` and at least one real vector element: `<path`, `<circle`, `<rect`, `<line`, `<polyline`, or `<polygon`.
3. No HTML error page (for example Cloudflare 403/503 responses).

> **HTTP client pitfall:** some default scripting HTTP clients (such as Python's bare `urllib.request`) may receive `403 Forbidden` from Iconify's edge CDN due to default User-Agent filtering. Using `curl` (`curl.exe` on Windows) works cleanly without workarounds.

### Optional JSON manifest (recommended for FigCraft `file.import`)

Encoding validated SVGs to base64 lets you import directly into FigCraft without copying files into restricted folders:

```python
import base64, json
from pathlib import Path

manifest = []
for svg_path in sorted(Path("icons").glob("*.svg")):
    raw = svg_path.read_bytes()
    assert len(raw) >= 100 and any(
        tag in raw for tag in (b"<path", b"<circle", b"<rect", b"<line", b"<polyline", b"<polygon")
    ), f"Invalid SVG: {svg_path}"
    manifest.append({
        "name": svg_path.name,
        "bytes": len(raw),
        "base64": base64.b64encode(raw).decode("ascii"),
    })
```

## 3. FigCraft (ArtCraft) MCP Adapter

### Importing SVGs
- Check `agent_folders` first. `file.import` with `{ path }` only reads inside the configured `read_folder`.
- Prefer `{ data: "<base64>", name: "refresh-cw.svg", x: 0, y: 0 }` so no extra files have to be placed inside `agent_folders`.
- Note: `file.import`'s `files: [...]` batch array accepts **images only**, not SVGs. To import multiple SVGs as one undo step, place individual `file.import` steps inside a `batch` call.

### Normalizing & componentizing
- Imported Lucide SVGs arrive as a `FRAME` (24×24, `clip: true`) containing `VECTOR`/`ELLIPSE`/`LINE`/`RECTANGLE` layers (sometimes inside a `GROUP`) with `scale` constraints and `currentColor` resolved to `#000000`.
- Rename frames to `Icon/<PascalName>` (for example `Icon/Refresh`, `Icon/AlertTriangle`).
- Rename generic groups to `Glyph` and vector primitives to `Stroke` (for outline sets) or `Fill` (for solid sets).
- Set uniform `strokeWeight` (for example `2.0` on a `24×24` outline box) and neutral default stroke color matching the design system's secondary/ink token (for example `#334155`).
- Run `component.createMultiple` across all imported icon frames on the `Components` page so every usage links to a main component.

### Component slots on buttons & banners
- **Buttons (`Button/Default`, `Button/Primary`):** add an `Icon/*` instance at index `0` (`14×14`, hidden by default), then bind two component properties:
  - `Show Icon` (`boolean`, default `false`)
  - `Icon` (`instanceSwap`, listing preferred `Icon/*` component IDs)
  This keeps text-only buttons untouched while allowing toolbar buttons to toggle and swap leading icons cleanly.
- **Alert banners (`AlertBanner/Warning`, `Danger`, `Success`):** switch root auto layout to `horizontal` (`crossAlign: "min"`, `gap: 8`), place the semantic icon at index `0` (`16×16`), and wrap title + message in a vertical `Content` frame (`sizingH: "fill"`, `sizingV: "hug"`, **`fills: []`**).
- **Instance property quirk:** if setting both a boolean (`Show Icon`) and an `instanceSwap` (`Icon`) property via `batch`, avoid mutating the main component's vector children in the exact same batch; run `node.set` on the main component first, then run `instance.setProperties` cleanly.

### Layout & visual pitfalls to verify
- **White default fills:** newly created auto-layout wrapper frames (`Content`, `Left`) often default to solid `#FFFFFF` in FigCraft — always pass `fills: []` explicitly so they do not paint white boxes inside tinted banners or hover rows.
- **`spaceBetween` menu rows:** when adding a leading icon to a row that has a right-aligned shortcut label, wrap `[Icon, Label]` in a horizontal `Left` frame (`gap: 8`, `fills: []`, `sizingH: "hug"`) so the label stays next to its icon instead of drifting to the center.
- **Recoloring nested strokes:** `node.set` on an instance's child `Stroke` layers cleanly overrides color (for example `#FFFFFF` on solid dark badges/primary buttons, semantic danger/warning/success hues on banners, accent tint on link buttons).
- **Saving under confinement:** `save_file` rejects paths outside `agent_folders.write_folder`. Never bypass confinement — keep changes live in the open FigCraft tab and ask the user to press `Ctrl+S` to save directly to the repository path.

## 4. Figma Adapter

The exact same Iconify sourcing, naming, and normalization rules apply to **Figma**:

1. **Import SVGs** into the `Components` (or dedicated `Icons`) page via Figma MCP tools, a local SVG-import plugin, or dragging validated `.svg` files onto the canvas.
2. **Normalize frames:** ensure every icon sits in a `24×24` frame (`Clip content` on, `Scale` constraints on inner vectors), name frames `Icon/<PascalName>`, rename inner vector layers consistently (`Stroke` or `Fill`), and unify stroke weight (`2px` for `lucide`/`tabler`) and default ink color (bound to a color variable/style when available).
3. **Create components:** select the normalized icon frames and create individual components (so each appears under `Icon/*` in the Assets panel).
4. **Add component properties:** on reusable buttons (`Button/Default`, `Button/Primary`), add a hidden leading icon instance wired to a `Show Icon` boolean property and an `Icon` instance-swap property with preferred values pointing to your `Icon/*` set.
5. **Apply & recolor:** replace standalone Unicode/emoji glyphs and button slots with component instances. Ensure icon frames stay transparent, keep `Left` wrapper auto-layout frames (`Fill: none`) on shortcut rows, and bind instance colors to semantic styles/variables.
6. **Verify & save:** inspect the Assets panel and check representative frames visually for stroke consistency, alignment, transparent wrappers, and contrast. Confirm changes are saved (or cloud-synced in Figma).

## 5. Coverage & Handoff Checklist

- [ ] User confirmed the icon set (or an existing Iconify-supported set was already documented in the project).
- [ ] Every icon name came from Iconify API search output (zero guessed names).
- [ ] Every SVG passed validation (`>= 100 bytes` + real vector element).
- [ ] All icons belong to one single family (or exceptions are explicitly justified and reported).
- [ ] Every `Icon/*` component contains vector geometry (zero empty frames).
- [ ] Stroke weight, box size per context (for example `12px` checkbox, `14px` toolbar/menu, `16px` dialog header/banner, `18px` status circle), and semantic color roles are consistent.
- [ ] Screenshots inspected for main view, component sheet, menu/shortcut rows, and tinted banners/modals.
- [ ] License attribution reported (for example `Lucide — ISC`, `Tabler — MIT`, `Phosphor — MIT`).
- [ ] Inline typographic characters inside prose/deltas (for example `255 → 175 GiB`) were left untouched unless requested otherwise.
