# Low-Poly, Triangle Reduction & Mesh Optimization Add-ons

Trusted free/open-source Blender add-ons focused on **reducing triangle/polygon count**, automatic retopology, and creating game-ready or optimized low-poly versions of dense meshes (sculpts, scans, AI-generated models).

**Trust level:** Prefer high-star, GPL-licensed, actively maintained GitHub repos or official Blender Extensions. Always review code. Built-in tools (Decimate, Remesh, QuadriFlow) are the safest starting point.

## Top Recommendations

| Add-on / Tool | Stars (approx) | What it does | Best for | Source |
|---------------|----------------|--------------|----------|--------|
| **CurioMesh** | ~118 | Free automatic retopology. Turns dense meshes/scans into clean all-quad low-poly. Part-by-part, camera-checked, live preview. Presets for Low Poly, Game Asset, Animation, etc. | Scans, sculpts, high-poly game assets → clean quads | [GitHub](https://github.com/CurioCrafter/CurioMesh) (GPLv3) |
| **Retopoflow** | ~3.4k | Full retopology suite (manual + assisted). Industry standard. | Precise hand retopology | [GitHub](https://github.com/CGCookie/retopoflow) / Extensions |
| **optiloops** | ~77 | Topology optimization by selectively removing loops (angle, seams, bevel, crease constraints). | Cleaning dense topology while preserving form | [GitHub](https://github.com/vilemduha/optiloops) |
| **blender-model-optimizer** | ~28 | Optimizes AI-generated models: geometry fix, material merge, multi-pass Decimate with UV-seam protection, planar pre-pass, normal bake. | AI 3D models for web/games | [GitHub](https://github.com/Hinneman/blender-model-optimizer) |
| **lowpolyzer** | - | Applies Remesh + Decimate for quick low-poly style. | Stylized low-poly look | [GitHub](https://github.com/JulienVanelian/lowpolyzer) |

## Other Useful Tools

| Tool | Notes | Source |
|------|-------|--------|
| **Built-in Decimate Modifier** | Collapse, Unsubdivide, Planar modes. Fastest and safest for most cases. Keeps UVs with Collapse. | Blender core |
| **Built-in Remesh / QuadriFlow** | Voxel remesh + quad retopology. | Blender core |
| **PolySlim** | QSlim algorithm decimation (older, platform binaries). | [GitHub](https://github.com/richard-sim/PolySlim) |
| **Blender-Object-Joiner** | Non-destructive join + voxel remesh + decimate. | [GitHub](https://github.com/bgivenb/Blender-Object-Joiner) |
| **retopology_tool** | Quadriflow automation with intensity slider + LOD generation + decimate fallback. | [GitHub](https://github.com/postsilver/retopology_tool) |
| **unregis-blender-tools** | Simple optimize tools (decimate, planar, remove doubles, etc.) for OpenSim/SL. | [GitHub](https://github.com/uriesk/unregis-blender-tools) |

## Quick Workflow Tips

1. **Start with built-in tools** — Decimate (Collapse) for speed while keeping UVs, or Voxel Remesh + QuadriFlow for clean quads.
2. **For scans/AI models** → try **CurioMesh** first (free, automatic, quality-checked).
3. **For game assets** → reduce to target triangle count, bake normals from high-poly, then export.
4. Always keep a backup of the original high-poly mesh.
5. Check silhouette and UV seams after aggressive reduction.

## How to Install

- Official Extensions: Edit → Preferences → Get Extensions → search.
- GitHub: Download release zip → Preferences → Add-ons → Install from Disk.

**Highest trust:** CurioMesh + Retopoflow + Blender’s native Decimate/Remesh.
