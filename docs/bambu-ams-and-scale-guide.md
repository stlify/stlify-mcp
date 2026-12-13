# Bambu Studio, OrcaSlicer & Print Scale Guide (Stlify AI)

Practical sizing and slicing reference for 3D models generated from a single photo via [Stlify AI](https://stlify.ai) or the Stlify MCP server (`https://stlify.ai/api/mcp`).

## Recommended Print Scales

| Subject | Target Size | Recommended Hardware | Layer Height | Related Guide |
|---|---|---|---|---|
| **1:64 Scale Car** | 70–75 mm length | MSLA Resin (or 0.2 mm FDM) | 0.05 mm resin / 0.08 mm FDM | [3D Model of Your Car](https://stlify.ai/blog/3d-model-of-your-car) |
| **1:43 Desk Car** | 100–110 mm length | 0.4 mm FDM | 0.12 mm + tree supports | [Car to STL Studio](https://stlify.ai/car-to-stl) |
| **Pet Figurine (Multi-Color AMS)** | 80–120 mm height | Bambu Lab AMS / Prusa MMU | 0.12 mm, Matte PLA | [3D Print Your Dog](https://stlify.ai/blog/3d-print-your-dog) · [DE: Hund 3D drucken](https://stlify.ai/de/hund-3d-druck) |
| **Cat Figurine** | 80–110 mm height | 0.4 mm FDM or Resin | 0.12 mm FDM / 0.05 mm resin | [3D Print Your Cat](https://stlify.ai/blog/3d-print-your-cat) |
| **Resin Keepsake** | 50–70 mm height | MSLA Resin + acrylics | 0.05 mm | Use GLB export as colour reference |

## Multi-Color AMS Slicing (Colour OBJ & 3MF)

- Export **Colour OBJ** (per-vertex RGB) or multi-colour **3MF** from Stlify AI at your target height (`20–300 mm`), optionally with a flat round display base.
- When importing into **Bambu Studio** or **OrcaSlicer**, start with **4 colour groups** (1 AMS unit). Raise by `+1` only if key details (such as a dark nose or car windows) merge into the body.
- Enable a prime tower + **Flush into infill** to limit purge waste, and prefer **Matte PLA** for natural-looking pet fur.
- Full walkthrough: [Import a Colour OBJ into Bambu Studio](https://stlify.ai/blog/multi-color-3d-print-from-photo)

## Free Browser Utilities (No Account Required)

- [Online STL Viewer & Watertight Checker](https://stlify.ai/stl-viewer)
- [85+ Free Print-Ready STL Models](https://stlify.ai/free-stl) (e.g. [Free Corgi Dog Figurine STL](https://stlify.ai/free-stl/corgi-dog))
- [Free Photo Lithophane Maker](https://stlify.ai/lithophane-maker)
