# Awesome Blender Skills & Full Pipeline Tools

Curated **trusted, high-star** open-source GitHub repositories for building complete models and full production pipelines in Blender (and strong alternatives).

Focus areas:
- AI / Agent Skills (MCP) that can take an order and build the whole thing
- Modeling, shading, colors, lighting, photorealistic looks
- VFX, animation, music & sound
- Only well-known, high-star, actively used projects (no random low-quality or suspicious repos)

**Safety note:** All listed projects are open-source with significant stars and community usage. Always review code yourself before running. High stars + known authors + open source = lowest risk, but no guarantee is absolute.

Stars approximate as of late Dec 2026.

## Table of Contents
- [Core AI Skills & MCP (Full Pipeline)](#core-ai-skills--mcp-full-pipeline)
- [Modeling & Complete Asset Creation](#modeling--complete-asset-creation)
- [Shading, Colors, Lighting & Photorealistic](#shading-colors-lighting--photorealistic)
- [VFX, Simulation & Particles](#vfx-simulation--particles)
- [Animation, Rigging & Motion](#animation-rigging--motion)
- [Music, Sound & Audio](#music-sound--audio)
- [Awesome Lists & Directories](#awesome-lists--directories)
- [Trusted Alternatives](#trusted-alternatives)

---

## Core AI Skills & MCP (Full Pipeline)

These are the ones you want if you give an order and want the skills to build everything (model → shade → light → animate → export).

| Repo | Stars | What it covers | License |
|------|-------|----------------|---------|
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | **~42k** | Community standard MCP. Live control of Blender for modeling, materials, lighting, animation, rendering. | GPL-3.0 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | **~10k** | 94+ specialist skills. Full pipeline: blockout, hard-surface, character, environment, UV, PBR materials, lighting, rigging, animation, export. Works with Cursor/Claude/Codex/Antigravity. | MIT |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | **~7.9k** | 28 professional Blender 5.x skills + headless tools. Modeling, UVs, PBR, baking, rigging, animation, QA, export. | MIT |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | **~6.1k** | Production skills for images, video, audio, 3D + expert teams that drive Blender (and Maya, Unreal, etc.). | - |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | **~40.5k** | Tiny Rust headless modeling engine + MCP for AI agents (fast alternative to headless Blender). | GPL-3.0 |

**Recommended stack:** Install `mcp-for-blender` + one of the big skill packs (`arjun988` or `EL4CTEO`). Then give the agent a clear order.

---

## Modeling & Complete Asset Creation

| Repo | Stars | Notes |
|------|-------|-------|
| [domlysz/BlenderGIS](https://github.com/domlysz/BlenderGIS) | ~10k | Terrain, GIS, real-world data |
| [a1studmuffin/SpaceshipGenerator](https://github.com/a1studmuffin/SpaceshipGenerator) | ~7.9k | Procedural spaceships |
| [hlorus/CAD_Sketcher](https://github.com/hlorus/CAD_Sketcher) | ~3.5k | Constraint-based sketching |
| [CGCookie/retopoflow](https://github.com/CGCookie/retopoflow) | ~3.4k | Professional retopology tools |
| [EpicGames/BlenderTools](https://github.com/EpicGames/BlenderTools) | ~3.5k | Game pipeline tools (Unreal) |
| [absolute-quantum/cats-blender-plugin](https://github.com/absolute-quantum/cats-blender-plugin) | ~4.1k | Character/model optimization (VRChat, Mixamo, etc.) |

---

## Shading, Colors, Lighting & Photorealistic

| Repo | Stars | Notes |
|------|-------|-------|
| [carson-katri/dream-textures](https://github.com/carson-katri/dream-textures) | ~8.3k | Stable Diffusion inside Blender for textures |
| [RodZill4/material-maker](https://github.com/RodZill4/material-maker) | ~6.8k | Procedural materials & texture painting (Godot-based, export friendly) |
| [DLR-RM/BlenderProc](https://github.com/DLR-RM/BlenderProc) | ~3.9k | Procedural pipeline for photorealistic synthetic images |
| Skill packs above | - | Contain dedicated materials, PBR, lighting, baking, and lookdev skills |

Also see `agmmnn/awesome-blender` for more lighting (Gaffer, Extra Lights) and shader tools.

---

## VFX, Simulation & Particles

Covered mainly through:
- Geometry Nodes skills inside the big skill packs
- Native Blender simulations + the MCP control
- Compositing skills (where present)

Popular related:
- Animation Nodes (older but still useful for motion graphics)
- Various free simulation helpers listed in awesome-blender

---

## Animation, Rigging & Motion

| Tool / Repo | Notes |
|-------------|-------|
| Skill packs (arjun988 & EL4CTEO) | Dedicated rigging + animation skills |
| Commotion | Motion graphics offset & timing |
| FreeMoCap / EasyMocap style | Markerless motion capture |
| Mesh2Motion | Auto-rigging alternative |
| CloudRig / BlenRig (see awesome-blender) | Feature-film quality rigging |

---

## Music, Sound & Audio

Blender has a Video Sequence Editor (VSE) and audio support. Related tools:
- Scenario Labs skills (audio + video)
- Agent video toolkits that include music/voice
- Native Blender sound baking and VSE

For full music production, pair with external tools (Audacity, etc.) and import.

---

## Awesome Lists & Directories

- [agmmnn/awesome-blender](https://github.com/agmmnn/awesome-blender) (~8.2k) — Best single curated directory of add-ons, MCP tools, assets, tutorials.
- [adamroszyk/awesome-3d-studio](https://github.com/adamroszyk/awesome-3d-studio) — Agent-focused 3D studio stack.

---

## Trusted Alternatives

| Repo | Stars | Best for |
|------|-------|----------|
| FreeCAD/FreeCAD | ~37k | Parametric CAD |
| openscad/openscad | ~11k | Code-based solids |
| JannisX11/blockbench | ~6.4k | Low-poly + pixel textures |
| cnr-isti-vclab/meshlab | ~6k | Mesh processing |
| Godot | Very high | Real-time / games |
| three.js | ~122k | Web 3D |

---

**How to use for a complete build:**
1. Install Blender + `mcp-for-blender`.
2. Add one of the big skill packs.
3. Give a clear, detailed order (reference images help a lot).
4. Let the agent use the skills to model, shade, light, animate, and export.

Contributions welcome for additional high-star trusted tools.
