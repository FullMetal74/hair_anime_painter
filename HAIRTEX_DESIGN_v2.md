# HairTex — Design Document v2.0
**Target: Claude Code implementation**
*Expands the existing `hairtex.html` single-file HTML5 app*

---

## 0. Context & Constraints

HairTex is a **fully offline, single-file HTML5 app** for painting stylized hair textures on UV sheets.
It detects non-transparent pixel "islands" and applies layered, non-destructive effects per island.

### Hard Constraints
- **Single HTML file** — HTML + CSS + JS, no build step, no server, no npm
- **No runtime external dependencies** — Google Fonts CDN is acceptable for UI only
- **All pixel ops** on `<canvas>` via `ImageData` + typed arrays
- **Target browser:** Chromium (Chrome/Edge) — File System Access API available
- **Fully offline** after first load

### Design Continuity
Keep the existing dark aesthetic: `#0c0c0f` background, `#111116` panel, `#7c6aff` accent,
JetBrains Mono + Syne fonts. Expand the sidebar; do not redesign the shell.

---

## 1. Existing Features (v1 — preserve all)

| Feature | Notes |
|---------|-------|
| Image load via button + drag/drop | Keep |
| Island detection: BFS, threshold, min-size, 4/8-way conn | Keep |
| Island list with color-coded labels, select/deselect | Keep |
| 12 gradient types (linear, radial, mirror, diagonal, spot) | Keep — upgrade with Color Ramp |
| 2-color gradient + opacity + 8 blend modes | Absorbed into Layer system |
| Apply to selected islands | Replace with Layer-based flatten |
| Undo stack (30 levels, raw ImageData snapshots) | Keep |
| Reset to original | Keep |
| Export PNG | Upgrade — see §8 |
| Island outlines overlay canvas | Keep |
| Zoom: 0.5x, 1x, 2x, 4x buttons | Upgrade — see §7 |
| Coordinate display in status bar | Keep |

---

## 2. Layer System

### 2.1 Architecture

Replace the current "apply directly to workData" model with a **non-destructive layer stack**.

```
Pipeline (re-flattened on every change):

  origData  ──────────────────── (never mutated, Uint8ClampedArray)
       │
       ▼
  scratch = copy of origData
       │
  ┌────┴──────────────────────────────┐
  │  for each layer (bottom to top):  │
  │    if !layer.visible: skip        │
  │    generate effect pixels         │
  │    composite onto scratch         │
  │    (respecting layer.islandMask)  │
  └───────────────────────────────────┘
       │
       ▼
  workData  ──────────────────── (written to canvas)
```

- The stack is **global** — shared across all islands.
- Each layer has an **island mask** controlling which islands it affects.
- Flattening is synchronous and runs immediately on any change.
- Performance target: ≤100ms for a 2048×2048 image with 10 layers.

### 2.2 Layer Data Model

```js
// A single layer
layer = {
  id:         string,           // crypto.randomUUID()
  name:       string,           // "Gradient 1", user-editable
  visible:    boolean,
  locked:     boolean,
  opacity:    number,           // 0.0–1.0
  blendMode:  string,           // see blend modes list in §2.5
  islandMask: Set<number>,      // island IDs this layer affects; empty = all islands
  effect:     EffectConfig,     // see §3 for all effect types
}
```

### 2.3 Layer Panel UI

Replace the current single "Apply" workflow with a Layers panel in the sidebar.

```
╔══════════════════════════════════╗
║ LAYERS                    [+ Add]║
╠══════════════════════════════════╣
║ [👁] [🔒] Layer name      [×]   ║
║       blend: Multiply  op: 80%  ║
║       islands: All / [2 sel]    ║
╠══════════════════════════════════╣
║ [👁] [🔒] Noise Edge      [×]   ║
╚══════════════════════════════════╝
      [▲ Up] [▼ Down] [Dupe]
```

- Click layer row → selects it, loads its effect settings into the panels below
- Drag to reorder (mouse drag on row, update array index)
- `[+ Add]` button → opens a small popup: pick effect type → creates new layer
- `[×]` deletes layer (with confirmation if stack has changes)
- `[👁]` toggles visibility without deleting
- `[🔒]` prevents accidental edits
- Double-click layer name → inline rename
- Island mask: "All Islands" checkbox + individual toggles mirroring the island list

### 2.4 Flattening

```js
function flattenLayers() {
  const W = canvas.width, H = canvas.height;
  const scratch = new Uint8ClampedArray(origData.data);

  for (const layer of layers) {
    if (!layer.visible) continue;
    const effectData = computeEffect(layer.effect, layer.islandMask);
    // effectData is same size as image, only pixels inside islandMask are set
    compositeLayer(scratch, effectData, layer.blendMode, layer.opacity, layer.islandMask);
  }

  workData = new ImageData(scratch, W, H);
  ctx.putImageData(workData, 0, 0);
  drawOverlay();
}
```

`computeEffect` is pure — same inputs → same outputs, no mutation.

### 2.5 Blend Modes (keep all v1 modes, add two)

| ID | Name | Formula (per channel, 0–1) |
|----|------|----------------------------|
| `replace` | Replace | `g` |
| `multiply` | Multiply | `o * g` |
| `screen` | Screen | `1 - (1-o)(1-g)` |
| `overlay` | Overlay | `o<.5 ? 2og : 1-2(1-o)(1-g)` |
| `add` | Add | `min(1, o+g)` |
| `soft` | Soft Tint | `(o+g)/2` |
| `burn` | Color Burn | `1 - (1-o)/g` |
| `dodge` | Color Dodge | `o/(1-g)` |
| `color` | Color (HSL) | replace H+S of `o` with H+S from `g`, keep L — **NEW** |
| `luminosity` | Luminosity | replace L of `o` with L from `g`, keep H+S — **NEW** |

---

## 3. Effect Types

All effects share a common wrapper but have type-specific parameters.

```js
effectConfig = {
  type: string,    // "gradient" | "gradient_map" | "border" | "noise" | "blur" | "hsl" | "overlay_img"
  params: object,  // type-specific, see below
}
```

---

### 3.1 Gradient (upgrade of v1)

```js
params = {
  type:      string,    // one of the 12 gradient types (keep all from v1)
  colorRamp: ColorRamp, // see §3.1.1 — replaces the old 2-color picker
}
```

#### 3.1.1 Color Ramp

Blender-style gradient editor embedded in the effect panel.

```js
colorRamp = {
  interpolation: "linear" | "constant" | "ease",
  stops: [
    { position: number,  // 0.0–1.0
      color: [r,g,b,a]   // 0–255 each; alpha used as stop opacity
    },
    // ... any number of stops, minimum 2
  ]
}
```

**UI — Color Ramp Editor:**
```
interpolation: [Linear ▾]

  ┌──────────────────────────────────────┐
  │  ░░░░░▒▒▒▒▒▒▒▒██████████████████  │  ← gradient preview bar (full width)
  └──────────────────────────────────────┘
       ▲              ▲         ▲
     stop 0         stop 1   stop 2       ← draggable diamond handles below bar

  [+ Add Stop]  [× Delete]
  Selected stop:  pos [0.45]  color [■ #4a2fff]
```

- Click bar → adds a new stop at that position
- Click handle → selects it (shows position + color picker below)
- Drag handle left/right → updates position
- Right-click handle → delete (min 2 stops enforced)
- `[+ Add Stop]` → adds at midpoint between two selected neighbors
- Interpolation dropdown: Linear (smooth lerp), Constant (hard steps), Ease (smoothstep)
- The gradient `t` value fed to the ramp comes from the same `gradT()` function as v1

**Evaluation function:**
```js
function evalRamp(ramp, t) {
  const stops = [...ramp.stops].sort((a,b) => a.position - b.position);
  if (t <= stops[0].position) return stops[0].color;
  if (t >= stops[stops.length-1].position) return stops[stops.length-1].color;

  for (let i = 0; i < stops.length - 1; i++) {
    const a = stops[i], b = stops[i+1];
    if (t >= a.position && t <= b.position) {
      const f = (t - a.position) / (b.position - a.position);
      const ft = ramp.interpolation === 'ease' ? f*f*(3-2*f) :
                 ramp.interpolation === 'constant' ? (f < 0.5 ? 0 : 1) : f;
      return lerpColor(a.color, b.color, ft);
    }
  }
}
```

---

### 3.2 Gradient Map (Grayscale Colorization)

Maps each pixel's **luminance** to a color from a Color Ramp.
This is the digital-art grayscale-then-colorize workflow.

```js
params = {
  colorRamp:  ColorRamp,     // maps luma 0→1 to colors
  preserveAlpha: boolean,    // default true
}
```

**How it works:**
1. For each pixel in the island, compute luminance: `L = 0.299R + 0.587G + 0.114B`  
   (normalized 0–1)
2. Evaluate `colorRamp` at position `L` → get output color
3. Composite onto layer with layer's blend mode + opacity

**Typical usage:**
- Paint your hair in grayscale (darks = shadows, lights = highlights)
- Add a Gradient Map layer on top in `Color` blend mode
- The stop at 0.0 = shadow color, 0.5 = midtone, 1.0 = highlight
- Instantly recolor by editing stops only

**UI:** Same Color Ramp editor as §3.1.1. No other parameters except "Preserve Alpha" checkbox.

---

### 3.3 Internal Border

Draws a border **inward** from each island's silhouette edge (only on non-transparent pixels).

```js
params = {
  thickness:  number,   // pixels, 1–50
  feather:    number,   // blur softness, 0 = hard, 1–20 = gaussian sigma
  colorRamp:  ColorRamp // border can also have a gradient (inner→outer or single color)
}
```

**Algorithm:**
1. Build a binary mask from the island pixels.
2. Run a **distance transform** (approximate, BFS-based): for each foreground pixel, compute distance to nearest background/edge pixel.
3. For pixels where `dist <= thickness`:
   - Compute `t = dist / thickness` (0 = at the very edge, 1 = at inner boundary)
   - Evaluate `colorRamp` at `t` to get border color
4. If `feather > 0`: apply a small box-blur to the generated border mask before compositing (not to the full image — just the border pixels, for performance).

**UI:**
```
thickness  [━━━━●━━━━━━━] 8px
feather    [━●━━━━━━━━━━] 2px (0=hard)
[Color Ramp Editor]
```

---

### 3.4 Noise

Adds procedural noise, with coordinate warping for organic shapes.

```js
params = {
  noiseType:   "value" | "perlin" | "simplex" | "fbm",
  seed:        number,          // integer, any value; controls the PRNG
  scale:       number,          // base frequency, 0.001–2.0
  octaves:     number,          // for fbm, 1–8
  persistence: number,          // fbm amplitude falloff, 0.1–1.0
  lacunarity:  number,          // fbm frequency multiplier, 1.0–4.0
  warpX:       number,          // coordinate warp amount on X axis, 0–200
  warpY:       number,          // coordinate warp amount on Y axis, 0–200
  warpScale:   number,          // frequency of the warp noise itself
  warpSeed:    number,          // separate seed for warp noise
  colorRamp:   ColorRamp,       // maps noise value 0→1 to colors
  maskType:    "none" | "edge" | "center" | "custom",
  maskSoftness: number,         // how quickly the mask fades, 0–1
}
```

**Coordinate Warping (the "drip/ragged border" feature):**

Instead of sampling noise at `(px, py)`, sample at:
```js
const warpNx = noise(px * warpScale + seed2, py * warpScale) * warpX;
const warpNy = noise(px * warpScale, py * warpScale + seed2) * warpY;
const noiseVal = noise((px + warpNx) * scale, (py + warpNy) * scale);
```

- Low warpX/Y + normal scale → smooth noise
- High warpX/Y → smeared, drippy, organic distortion
- High warpX only → vertical drip streaks
- High warpY only → horizontal streaks

**Mask Types:**
- `none`: noise applies uniformly to full island
- `edge`: noise fades to zero toward island center (affects borders only)
- `center`: noise fades to zero toward island edges (affects center only)
- `custom`: a second BW threshold controls the mask (future extension, stub for now)

**Seed control:**
```
seed     [        42      ] [🎲 Random]
warp seed [      128      ] [🎲 Random]
```
The `🎲` button generates a new random integer and recomputes.

**Noise implementations** (all pure JS, no libraries):
- **Value noise:** hash-based (use a deterministic hash of `floor(x), floor(y), seed`), bilinear interpolation
- **Perlin noise:** classic gradient noise, seed controls gradient table shuffle
- **fBm:** sum of `octaves` value/perlin noise layers at increasing frequencies

---

### 3.5 Blur / Feather

Applies a Gaussian blur to island pixels only (does not bleed outside island boundary).

```js
params = {
  radius:     number,    // sigma in pixels, 0.5–20
  blurAlpha:  boolean,   // whether to also blur the alpha channel
  clampEdge:  boolean,   // if true, pixels at island edge do not sample outside (avoids dark halo)
}
```

**Algorithm:**
- Separable Gaussian blur (two-pass: horizontal then vertical) for performance
- `clampEdge = true`: when sampling outside the island mask, clamp to nearest valid pixel
- Useful as: soften any effect, feather island edges for compositing, create glow

---

### 3.6 HSL Adjust

Shifts hue, saturation, and lightness for each island pixel.

```js
params = {
  hue:        number,    // -180 to +180 degrees
  saturation: number,    // -100 to +100 (additive)
  lightness:  number,    // -100 to +100 (additive)
}
```

Conversion: RGB → HSL → adjust → RGB. All in JS.

---

### 3.7 Overlay Image

Loads a secondary image and composites it over the main canvas.

```js
params = {
  imageDataURL: string,     // base64 PNG/JPG stored in the config
  x:            number,     // offset from canvas origin, pixels
  y:            number,
  width:        number,     // display width (can scale)
  height:       number,
  rotation:     number,     // degrees
  blendMode:    string,     // same modes as §2.5
  opacity:      number,
  usedAsMask:   boolean,    // if true, use luminance of overlay as alpha mask
  maskInvert:   boolean,    // invert the mask
  maskSoftness: number,     // threshold softness for mask mode
  clampToIslands: boolean,  // if true, overlay only affects active island pixels
}
```

**Transform controls UI:**
```
  [Drag]  x [   124  ]  y [  58   ]
  [Scale] w [   512  ]  h [ 512   ]   [🔗 Aspect lock]
  Rotation [  ─────●──────  ] 0°
```

- When "Drag" mode is active: click+drag directly on the canvas to reposition the overlay image
- Scroll wheel over overlay: scales it (if aspect-locked)
- Shift+drag: move in 45° increments
- The overlay image handles appear as a dashed bounding box with corner/edge handles on the overlay canvas

**Mask mode:**
- "Use as Mask" checkbox: the overlay's luminance drives the alpha of what gets applied to the main image
- Useful for: loading a custom noise/grunge texture and using it as a stencil

**Storage note:** The overlay's image data is stored as a base64 dataURL in the effect params so it survives config save/load (§6).

---

## 4. Keyboard Shortcuts

Implement via `document.addEventListener('keydown', ...)`. Block shortcuts when focus is in a text input.

| Key | Action |
|-----|--------|
| `Z` | Undo last flatten snapshot |
| `Ctrl+Z` | Same |
| `Shift+Z` | Redo (add a redo stack, 30 levels) |
| `Ctrl+S` | Quick Save (overwrite last saved file) |
| `Ctrl+Shift+S` | Export PNG (Save As dialog) |
| `A` | Select all islands |
| `D` | Deselect all islands |
| `[` | Zoom out (cycle: 0.25→0.5→1→2→4) |
| `]` | Zoom in |
| `Space + drag` | Pan canvas |
| `F` | Fit image to window |
| `Tab` | Cycle to next layer |
| `V` | Toggle before/after (hold or toggle — shows origData while held) |
| `H` | Toggle island outline overlay |
| `1–9` | Select layer by index |

**Before/After (V key):**
While `V` is held (or first press if toggled): display `origData` on canvas without flattening.
Release (or second press): display `workData` again. Status bar shows "[ BEFORE ]" indicator.

---

## 5. Noise Implementation Detail

Use a **seeded PRNG** (xorshift32 or mulberry32) to generate deterministic hash values.

```js
// Mulberry32 — simple, fast, good distribution
function mulberry32(seed) {
  return function() {
    seed |= 0; seed = seed + 0x6D2B79F5 | 0;
    let z = Math.imul(seed ^ seed >>> 15, 1 | seed);
    z = z + Math.imul(z ^ z >>> 7, 61 | z) ^ z;
    return ((z ^ z >>> 14) >>> 0) / 4294967296;
  }
}

// Build gradient/value tables from seed at layer creation time
function buildNoiseTables(seed) { ... }
```

All noise functions take `(x, y, tables)` — tables are pre-built from seed.
Rebuild tables only when seed changes, not on every pixel.

---

## 6. Config Save / Load

Config = the layer stack + effect parameters. Does **not** include island data or image data
(except overlay images which are embedded as base64).

### 6.1 Config Format (JSON)

```json
{
  "version": 2,
  "created": "2025-03-16T...",
  "layers": [
    {
      "id": "...",
      "name": "Gradient 1",
      "visible": true,
      "locked": false,
      "opacity": 0.85,
      "blendMode": "multiply",
      "islandMask": "all",
      "effect": {
        "type": "gradient",
        "params": {
          "type": "top-bot",
          "colorRamp": {
            "interpolation": "linear",
            "stops": [
              { "position": 0.0, "color": [255,200,100,255] },
              { "position": 1.0, "color": [80,20,10,255] }
            ]
          }
        }
      }
    }
  ]
}
```

### 6.2 Save Config

- Button: `[💾 Save Config]` → opens File System Access API `showSaveFilePicker` with `.hairtex.json` extension suggestion
- Serializes `layers` array to JSON, pretty-printed

### 6.3 Load Config

- Button: `[📂 Load Config]` → opens `showOpenFilePicker` filtering `.json` / `.hairtex.json`
- Parses JSON, validates `version` field
- Rebuilds layer UI from data
- Triggers `flattenLayers()`
- Shows warning if version mismatch: "Config saved with an older format, some features may differ."

### 6.4 Config Presets (built-in)

Include 3–5 built-in presets accessible from a `[Presets ▾]` dropdown:
- **Warm Highlights** — gradient map, warm orange→shadow brown
- **Cel Shaded** — gradient (top→bot, constant interpolation), strong 3-stop ramp
- **Edge Detail** — internal border layer + noise edge layer
- **Grayscale to Blue-Black** — gradient map for dark blue-black hair

---

## 7. Zoom & Pan Upgrade

### 7.1 Zoom

Replace the 4-button zoom with a continuous system.

```js
zoomState = {
  level: 1.0,   // current scale factor
  min:   0.1,   // 10%
  max:   16.0,  // 1600%
  step:  0.25,  // for [/] keys and scroll
  originX: 0,   // canvas pixel the view is centered on
  originY: 0,
}
```

**Input methods:**
- `Ctrl + scroll wheel` over canvas → zoom toward cursor position (like Photoshop)
- `[` / `]` keys → step zoom in/out
- Zoom presets bar (keep existing buttons): add `0.25x`, `0.5x`, also a `[Fit]` button
- Input field showing current zoom % (editable, press Enter to apply)

**Canvas wrapper** becomes `position:relative; overflow:hidden` with the canvas translated
via `transform: scale(zoom) translate(panX, panY)` for sub-pixel accuracy.

### 7.2 Pan

- `Space + drag` → pan (cursor becomes grab hand)
- Middle mouse button + drag → pan
- When zoomed in, scrollbars appear on the canvas wrapper

---

## 8. Quick Save / Save Upgrade

### 8.1 Quick Save (`Ctrl+S`)

Uses the **File System Access API** (`window.showSaveFilePicker`) on first save,
then stores the `FileSystemFileHandle` in memory for subsequent quick saves.

```js
let savedFileHandle = null;

async function quickSave() {
  if (!savedFileHandle) {
    // First time: show picker
    savedFileHandle = await window.showSaveFilePicker({
      suggestedName: 'hair_textured.png',
      types: [{ description: 'PNG Image', accept: {'image/png': ['.png']} }]
    });
  }
  // Write current workData directly to the same file
  const writable = await savedFileHandle.createWritable();
  const blob = await canvasToBlob(canvas);
  await writable.write(blob);
  await writable.close();
  setStatus('Quick saved ✓');
}
```

- Status bar shows last save path/filename
- `Ctrl+Shift+S` always opens picker regardless of `savedFileHandle`

### 8.2 Export with Options

Small modal popup triggered by `[↓ Export]` button:
```
Export PNG
┌──────────────────────────┐
│ ◉ Current view           │
│ ○ Original + layers      │
│ ○ Layer mask only        │
│                          │
│ Include overlay: [ ]     │
│ Flatten alpha:   [✓]     │
│                          │
│  [Export]   [Cancel]     │
└──────────────────────────┘
```

---

## 9. Implementation Plan (Suggested Order for Claude Code)

Implement in this order to keep the app working at each step:

1. **Refactor into Layer system** — wrap v1 single-apply into a "Layer 0", add flatten pipeline, layer panel UI (select/add/delete/reorder). No new effects yet, just gradient.
2. **Color Ramp** — replace 2-color pickers with the ramp editor; update gradient effect + flatten.
3. **Gradient Map** — new effect type; reuse ramp editor component.
4. **Keyboard shortcuts** — add all from §4; Before/After toggle.
5. **Zoom/Pan upgrade** — replace zoom buttons with continuous system.
6. **Noise effect** — implement mulberry32, value noise, fBm, coordinate warping, seed UI.
7. **Internal Border** — distance transform BFS, feather, ramp.
8. **Blur/Feather** — separable Gaussian, island-clamped.
9. **HSL Adjust** — simple, fast to implement.
10. **Overlay Image** — drag/drop load, transform handles, mask mode.
11. **Config Save/Load** — JSON serialization, File System Access API.
12. **Quick Save** — FileSystemFileHandle persistence, Ctrl+S.
13. **Built-in presets** — wire up 3–5 config presets.
14. **Polish** — status bar messages, undo/redo for layer changes, keyboard shortcut help overlay (`?` key).

---

## 10. File Structure

Everything remains in a single `hairtex.html` file, organized as:

```
hairtex.html
  <style>          CSS — all UI styles
  <body>           HTML shell (sidebar + main canvas area)
  <script>
    // §A  Constants & CSS variables
    // §B  State variables
    // §C  PRNG & Noise
    // §D  Color utilities (hex2rgb, rgb2hsl, evalRamp, lerpColor, blendModes)
    // §E  Island detection
    // §F  Effect compute functions (one per effect type)
    // §G  Flatten pipeline
    // §H  Layer management (add, remove, reorder, duplicate)
    // §I  UI rendering (layer panel, color ramp editor, effect panels)
    // §J  Canvas interaction (zoom, pan, overlay drag)
    // §K  File I/O (load image, quick save, export, config save/load)
    // §L  Keyboard shortcuts
    // §M  Init
  </script>
```

---

## 11. Open Questions / Decisions Left to Claude Code

- **Undo granularity:** current undo saves full `ImageData` (memory-heavy). Consider whether layer-level undo (undo adding a layer, undo changing a param) is preferable for the layer system — or keep the flattened-image undo stack for simplicity.
- **Overlay image storage:** base64 in JSON config will make files large. Acceptable for the offline workflow, but worth noting.
- **fBm vs Simplex:** implementing true Simplex is more complex than value noise fBm. Simplex can be added as a later improvement; ship with Value + fBm first.
- **Color Ramp in Overlay Image:** the overlay image effect does not have its own color ramp — it uses the overlay image's own colors. This is intentional.
- **Redo stack:** implement alongside undo in step 4, not as an afterthought.

---

*End of Design Document — HairTex v2.0*
