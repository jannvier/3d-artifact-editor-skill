---
name: 3d-artifact-editor
description: Use whenever you build a 3D artifact, 3D preview, character/product mockup or any visual the user will tweak by hand. It opens a 760×960 split view, a live WebGL viewport (Blender-style orbit, pan, zoom) over a Properties panel (Transform, Material, Face, Lighting, Camera, World, Motion, Timeline, Output). Copy Code exports three.js, GLSL, a Blender bpy script or a generative-AI prompt, so values picked in the browser carry over to the final tool.
---

# 3D Artifact Editor

A ready-made editor shell for 3D artifacts. People who don't use Blender or Illustrator directly can still shape the result with plain sliders, and their choices come back to you as code.

Start from `templates/Main.dc.html`. Change the object and its parameters, and keep the shell.

## Output size: always the same

- Artboard frame **760 × 960** (portrait), `"expand": "fill"`, `"launch": {"view": "focused", "file": "Main.dc.html"}`.
  This matches the artifact side pane, so the page appears at natural size there instead of being scaled down.
- Layout inside: viewport on top, Properties panel docked at the bottom (340 px, drag the divider to resize). The user can switch the dock to the right in Settings.
- `templates/canvas.json` already has these values. Copy it as is and change only `title`.

## How to build (Claude artifacts)

1. Call the artifacts guide with intent `design`, then `create_from_type` for the Design type. Use the title the user gave.
2. Write `project/canvas.json` from `templates/canvas.json`, with the title changed.
3. Write `project/Main.dc.html` from `templates/Main.dc.html`, then adapt it (next section).
4. Publish both files in one call.
5. Verify (see Verification) before telling the user it is done.

Outside Claude artifacts the same file runs with `preview/index.html`, a minimal runner for the `.dc.html` format.

## Adapting the template

Everything is data-driven in the `Component` class:

| What | Where | Notes |
|---|---|---|
| Sliders | `this.SL` | `{ k, tab, label (Korean), en ('English · note'), min, max, def, fmt }`. Integer steps; `fmt` turns the raw value into a readout. |
| Option buttons | `this.CH` | `opts` are the stored values. `'한국어 (English)'` strings show English in Mixed/English modes. |
| Colors | `this.COLORS` | Preset chips are R, G, B, C, M, Y, K plus a Custom picker. |
| Text fields | `this.TXT` | Used by the generative-AI output. |
| Tabs | `this.TABS` | `[id, Korean, English]`. |
| Geometry | `initGL()` box VAO, `drawGL()` model matrix | Box today. Replace it with the subject's own geometry. |
| Face decals | `drawFeatures()` | A 2D canvas texture on the front face. Remove it if the subject has no face. |
| Exports | `exportCode()` | One branch per engine. Keep the four engines. |

Keep parameter names that the user already knows across artifacts (Key Power, Roughness, Squash & Stretch…), so their habits carry over.

## Shell rules (keep these)

- **Language**: three modes in Settings. Mixed (default) shows industry terms in English (Key Power, Roughness, Front/Top, Play) and keeps everyday words in Korean. 한국어 shows Korean labels with small English. English shows English only.
- **Header row** right of "Properties": Settings (gear) | Reset All (circular arrow) | Undo · Redo | **Copy Code** (borderless text button; 한국어 mode: "코드 복사"). 10 px between groups. There is no per-tab reset.
- **Settings popover** (gear): Theme (dark default), Liquid Glass (on by default), Panel dock (bottom/right), Language, Layout A–E. It floats outside the panel so it is never clipped.
- **Layouts**: C Inspector is the default (name | slider | value per row, aligned columns). A Stack, B Side Tabs, D Focus and E Cards stay selectable.
- **Visual style**: Helvetica for Latin, Apple SD Gothic Neo then Nanum Gothic for Hangul. Set it on the root element too, because a body rule alone gets overridden by the canvas host. No bold anywhere: build hierarchy from size, contrast, spacing and grouping. No box borders, since fills already separate boxes. Buttons and inputs need an explicit `border: none`. Keep borders only on color chips (black chip on dark ground), guides and row dividers. Apple-style selection: a translucent white pill instead of blue. Primary button: white fill with black text in dark mode.
- **Controls fill the row**: option buttons and color chips stretch to full width, with labels centered.
- **Row heights**: slider rows 30 px, option buttons 28 px, chips 24 px, row padding 5 px.
- **Sliders**: drawn without a border. A 4 px track with a white filled part and a 14 px round thumb.
- **Viewport**: drag to orbit, Shift+drag to pan, scroll or pinch to zoom. Front / Right / Top / Ortho / Home buttons sit under the axis gizmo. A grid floor shows red X and green Y lines. Default camera distance is 8 m. The engine name appears top-left. The title sits bottom-right at 50 % opacity.
- **Motion vs Timeline**: Motion says what moves and how (preset, amplitude, squash & stretch, overshoot, follow-through, wiggle, camera move). Timeline says when (play, rewind, scrub, duration, hold, phase, easing, direction, fps). Nothing moves by default.
- **Undo/Redo**: every parameter change goes through `commit()`. Slider drags are grouped into one history step.
- **Copy Code**: copies the selected engine's format plus a JSON dump of every value. If clipboard access is blocked, a selectable text box appears instead. There is no summary box at the bottom.

## Verification

Do this every time, before telling the user it works:

1. Logic: extract the `<script type="text/x-dc">` body, stub `DCLogic` in Node, call `renderVals()` for each tab, layout and language. Check that every `{{hole}}` in the markup has a key in the returned object. Check that the Blender export parses (`python3 -c "import ast; ast.parse(...)"`).
2. Rendering: serve this skill folder (`python3 -m http.server 5131` inside it) and open `http://localhost:5131/preview/`. To preview another file, add `?file=<path>`. Read the console for `[buroid shader]` / `[buroid link]` errors. Take a screenshot of the viewport and of the panel.
3. Inspect what you published: read the artifact back and diff it against the file you tested.

## Known limits

- WebGL2 is required. The viewport shows a notice otherwise.
- The preview renderer is a small hand-written WebGL2 engine, not three.js. It follows the same lighting model (Lambert + Blinn-Phong, ACES-style tone curve), but Blender and three.js renders will differ slightly.
- Bloom, env-map intensity and bevel affect the export only.
