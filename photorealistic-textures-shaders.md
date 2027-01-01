# Photorealistic Textures, PBR Shaders & Materials

Tools and resources for achieving **photorealistic-level textures and shaders** in Blender (Cycles / AgX). Focus on free/open-source, trusted options.

## Core Principles for Photorealism

- Use **Principled BSDF** (or OpenPBR where available) with proper energy conservation.
- Multi-scale roughness breakup is the #1 lever for realism (macro + meso + micro detail).
- Bake high-poly detail into normal/height maps.
- Prefer tileable or properly UV-mapped textures. Triplanar for quick results.
- AgX or Filmic color management.

## High-Quality Free Add-ons & Tools

| Tool | Stars / Trust | What it does | Best for | Source |
|------|---------------|--------------|----------|--------|
| **Ucupaint** | High (Extensions) | Layer-based texture painting, masks, baking | Hand-painting photoreal surfaces | Extensions / [GitHub](https://github.com/ucupumar/ucupaint) |
| **Dream Textures** | ~8.3k | Local Stable Diffusion textures & seamless tiles | Quick AI base textures | [GitHub](https://github.com/carson-katri/dream-textures) |
| **Diffused Texture Addon** | ~267 | Geometry-aware AI texture generation (ControlNets, multi-view bake) | Projecting AI textures onto meshes | [GitHub](https://github.com/FrederikHasecke/diffused-texture-addon) |
| **Principled Baker** | ~383 | One-click PBR baking from Principled BSDF | Baking procedural materials | [GitHub](https://github.com/danielenger/Principled-Baker) |
| **Mat-Baker** | Newer | Bake procedural materials into full PBR packs (Unreal/Unity/glTF presets, ORM, UDIM) | Game-engine ready texture packs | [GitHub](https://github.com/SANJAYA3D/Mat-Baker) |
| **PlaneToPBR** | ~27 | One-click PBR plane from single image (AI maps) | Quick environment planes | [GitHub](https://github.com/ScarlettStudios/PlaneToPBR) |
| **FIELDWORK** | Newer | 54 procedural texture/mapping nodes | Procedural photoreal materials | [GitHub](https://github.com/purzbeats/fieldwork) |
| **pbr-lookdev** | Newer | Layered PBR system with auto texture scan | Complex layered materials | [GitHub](https://github.com/BHiMAX/pbr-lookdev) |

## Skills / Methodologies

- [Dalizi2026/blender-commercial-director](https://github.com/Dalizi2026/blender-commercial-director) — Universal AI Photorealistic PBR Methodology (6-layer stack, calibrated presets). Useful for agents.

## Free Texture Sources (pair with the tools above)

- [Poly Haven](https://polyhaven.com/) — CC0 PBR textures, HDRIs, models
- [ambientCG](https://ambientcg.com/)
- [Texture Haven](https://texturehaven.com/)
- Blender’s built-in Procedural Textures + Noise/Voronoi for base variation

## Recommended Workflow for Photoreal

1. Block out with simple Principled materials.
2. Use **Ucupaint** or procedural nodes (FIELDWORK) for base color + roughness variation.
3. Generate or project detail with **Dream Textures** / **Diffused Texture**.
4. Bake with **Principled Baker** or **Mat-Baker** if exporting.
5. Add multi-scale roughness, micro-detail, and proper normal maps.
6. Light with HDRI (Poly Haven) + AgX.

**Highest trust starting points:** Ucupaint + Dream Textures + Poly Haven textures + native Principled BSDF.
