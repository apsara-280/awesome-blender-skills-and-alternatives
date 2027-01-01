# Blender Skills & MCP for Antigravity

Antigravity (Google’s agent IDE) loads skills from `.agents/skills/` (workspace) or `~/.gemini/config/skills/` (global) and connects to Blender via MCP servers. All listed options are free/open-source. Prefer actively maintained repos with clear licenses (GPL/MIT).

## Best Overall (Highest Trust + Explicit Antigravity Support)

| Repo | Stars (approx) | Notes for Antigravity |
|------|----------------|-----------------------|
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | ~10.6k | **Recommended starting pack.** 94+ specialist skills (modeling, materials, lighting, animation, VFX, export). Explicit `--agent antigravity` installer. Copy to `.agents/skills/`. |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | ~8.8k | Professional skills for Blender 5.x. Copy skill folders to Antigravity skills directory. |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | ~43k | Community-standard MCP connection layer. One-line installer supports Antigravity. Core dependency for most skills. |
| [carlosh7/blender-mcp](https://github.com/carlosh7/blender-mcp) | High activity | Most complete MCP (~223–248 tools). Explicit Antigravity / HTTP/SSE support. Modeling, materials, lighting, animation, physics, UV, rigging, VLM feedback. |

## Antigravity-Optimized / Specialist Skills & MCP

| Repo | Stars | Description | Trust Notes |
|------|-------|-------------|-------------|
| [TumTechnic/Neo-blender-claude-plugin](https://github.com/TumTechnic/Neo-blender-claude-plugin) | Newer | Full native Antigravity support. 8 specialist skills (Geometry Nodes, Shaders, Rigging, bpy) + subagent + rules. Designed around Antigravity’s built-in Blender MCP tools. | Purpose-built for Antigravity; clear structure |
| [mezallastudio/antigravity-blender-mcp](https://github.com/mezallastudio/antigravity-blender-mcp) | ~86 | MCP server optimized for Antigravity IDE + Gemini 3 Pro. 17 tools (primitives, materials, sculpt, export, blueprints). | Active, Antigravity-focused |
| [flavioflavioflavio/blender-mcp-antigravity](https://github.com/flavioflavioflavio/blender-mcp-antigravity) | Newer | Fusion of ahujasid + mezallastudio. ~30 tools tailored for Antigravity. | Combines two established bases |
| [JohanScheepers/Blender-to-Antigravity](https://github.com/JohanScheepers/Blender-to-Antigravity) | Newer | Blender 5.1+ ↔ Antigravity via MCP. Scene queries, Geometry Nodes auto-documentation, cleanup workflows. | Clear documentation |
| [vamshicreates/image-to-blender](https://github.com/vamshicreates/image-to-blender) | Newer | Agent skill: turns reference images into editable Blender scenes. Explicit Antigravity install path (`.agents/skills/`). Auto-sets up MCP. | Useful image-to-scene workflow |
| [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) | ~395 | Game-dev focused skills (image-to-3D, rigging). Explicit Antigravity install. | Game pipeline oriented |
| [tattooinmtl/MCP_Server_blender](https://github.com/tattooinmtl/MCP_Server_blender) | Newer | Streamable-HTTP MCP bridge for Blender 5.2 LTS. Works with Antigravity and many clients. | In-process, portable |
| [yura9011/blender-mcp-antigravity](https://github.com/yura9011/blender-mcp-antigravity) | ~12 | Windows-optimized MCP for Antigravity. 21+ tools + PolyHaven/Sketchfab/Hyper3D integrations. | Windows-focused, practical |

## Useful Companion Add-ons (pair well with AI agents)

These traditional free add-ons are highly useful when an agent is driving Blender:

| Add-on | Why useful with agents | Source |
|--------|------------------------|--------|
| LoopTools | Essential mesh tools (circle, bridge, relax) | Blender Extensions |
| Bool Tool | Fast booleans for hard-surface | Extensions |
| F2 | Faster face creation | Extensions |
| Ucupaint | Layer-based texture painting | Extensions / GitHub |
| Retopoflow | Assisted retopology | [GitHub](https://github.com/CGCookie/retopoflow) |
| CurioMesh | Automatic low-poly retopology | [GitHub](https://github.com/CurioCrafter/CurioMesh) |
| cats-blender-plugin | Model optimization (VRChat, Mixamo, etc.) | [GitHub](https://github.com/absolute-quantum/cats-blender-plugin) |

## Quick Install for Antigravity

### Recommended skills pack (arjun988)
```bash
# One command (Node 18+)
npx --yes github:arjun988/blender-skills -- --agent antigravity

# Lite pack
npx --yes github:arjun988/blender-skills -- --agent antigravity --pack lite

# Manual
mkdir -p .agents/skills
# copy skill folders into .agents/skills/
# Global: ~/.gemini/config/skills/
```

### MCP connection
1. Install `uv`
2. Install BlenderMCP addon inside Blender
3. In Blender sidebar (N) → BlenderMCP → Connect
4. Configure MCP in Antigravity (`~/.gemini/config/mcp_config.json` or project `.agents/mcp_config.json`)

Example config:
```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"]
    }
  }
}
```

## Recommended Stack for Antigravity

1. **Connection:** `ahujasid/mcp-for-blender` (most popular) or `carlosh7/blender-mcp` (most tools)
2. **Skills:** `arjun988/blender-skills` with `--agent antigravity` (full production pipeline)
3. **Tighter Antigravity focus:** Add `TumTechnic/Neo-blender-claude-plugin` or `mezallastudio/antigravity-blender-mcp`
4. **Image-to-scene:** `vamshicreates/image-to-blender`
5. **Game assets:** `majidmanzarpour/blender-game-skills` + companion add-ons above

All are open-source. Prefer high-star / actively maintained ones, but lower-star options listed here were checked for clear purpose, documentation, and legitimate structure. Always review code before use.

**Tip:** After installing skills, restart Antigravity so it picks up the new `.agents/skills/` folders. Skills execute live inside Blender via the MCP connection.
