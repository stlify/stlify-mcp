# STL Prep, Binary File Size Math & Slicer Reference (2026)

Practical technical reference for preparing AI-generated and scanned 3D meshes for FDM and resin 3D printing.

## 1. Binary STL Size Formula & Safe Triangle Targets
Every binary STL uses an 84-byte header plus **50 bytes per triangle** (`size_bytes = 84 + 50 * triangles`):

| Mesh Type | Triangles | Exact Binary STL Size | Practical Slicer Note |
|---|---|---|---|
| Compact miniature | 75,000 | 3.75 MB | Slices instantly; crisp on 0.4 mm nozzle |
| FDM figurine sweet spot | 150,000 | 7.50 MB | Ideal balance for 80–120 mm figurines |
| High-detail figurine | 300,000 | 15.00 MB | Under Tinkercad 25 MB cap |
| Tinkercad ceiling | 500,000 | 25.00 MB | Decimate before importing to Tinkercad |

- Check triangle count, mm dimensions, volume, and watertightness locally in your browser (no upload, no login): [Free Online STL Viewer](https://stlify.ai/stl-viewer)
- Full decimation workflow (Bambu Studio Simplify & Blender Decimate): [How to Reduce STL File Size](https://stlify.ai/blog/how-to-reduce-stl-file-size)
- Converting `.glb` to `.stl` without the 1,000× metre-to-millimetre scale trap: [Convert GLB to STL](https://stlify.ai/blog/convert-glb-to-stl)

## 2. Adding a Fused Display Base & Organic Tree Supports
- **Base thickness:** 2–5 mm minimum on FDM (1 mm discs curl on PEI sheets).
- **Overlap (sink):** Embed lowest feet **0.5–0.8 mm** (default 0.6 mm) into the base top so the slicer prints one continuous solid.
- **Browser-local base/loop/text merging (Manifold solid union, no login):** [Free Online STL Editor](https://stlify.ai/stl-editor) · Guide: [How to Add a Base to an STL File](https://stlify.ai/blog/add-a-base-to-an-stl)
- **OrcaSlicer / Bambu Studio miniature profile:** `0.08–0.12 mm` layers (0.4 mm nozzle) or `0.06–0.08 mm` (0.2 mm nozzle), **Arachne** walls, 3 wall loops, 10–15% **Gyroid** infill, outer wall `35–50 mm/s`, **Organic Tree** supports on build plate only (`0.16–0.20 mm` Top Z-distance).
- Full guides: [OrcaSlicer Settings for Miniatures](https://stlify.ai/blog/orca-slicer-settings-for-miniatures) · [Tree Supports for Miniatures](https://stlify.ai/blog/tree-supports-for-miniatures)

## 3. Backlit White PLA Lithophanes (Free Browser Generator)
- **Orientation:** Print standing upright (along Y-axis on bed-slingers) with a 6–8 mm brim for 100+ X/Y shading transitions instead of ~20 coarse Z-layer steps.
- **Thickness & infill:** `0.8 mm` min to `3.0–3.2 mm` max, `100%` infill (or 6–8 wall loops), `0.12 mm` layers in standard white/ivory PLA.
- **Free zero-upload generator:** [Free Online Lithophane Maker](https://stlify.ai/lithophane-maker) · Guide: [How to Make a Lithophane](https://stlify.ai/blog/how-to-make-a-lithophane)
