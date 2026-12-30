# Blender Skills & MCP for Antigravity

Antigravity (Google’s agent IDE) can load skills from `.agents/skills/` (workspace) or `~/.gemini/config/skills/` (global) and connect to Blender via MCP servers. All listed options are free/open-source.

## Best Overall (Explicit Antigravity Support)

| Repo | Stars (approx) | Notes for Antigravity |
|------|----------------|-----------------------|
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | ~10.3k | **Recommended starting pack.** 95 specialist skills (modeling, materials, lighting, animation, VFX, export). Explicit `--agent antigravity` installer. Copy to `.agents/skills/`. |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | ~8.4k | Professional 28 skills for Blender 5.x. Copy skill folders to Antigravity skills directory. |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | ~42.5k | Community-standard MCP connection layer. Works with Antigravity (one-line installer supports it). |

## Antigravity-Specific / Optimized MCP & Skills

| Repo | Stars | Description |
|------|-------|-------------|
| [TumTechnic/Neo-blender-claude-plugin](https://github.com/TumTechnic/Neo-blender-claude-plugin) | Newer | Full Antigravity support. 8 specialist skills (Geometry Nodes, Shaders, Rigging, bpy) designed around Antigravity’s built-in Blender MCP tools. Includes subagent + rules. |
| [mezallastudio/antigravity-blender-mcp](https://github.com/mezallastudio/antigravity-blender-mcp) | ~86 | MCP server optimized for Antigravity IDE + Gemini 3 Pro. 17 tools (primitives, materials, sculpt, export, blueprints). |
| [carlosh7/blender-mcp](https://github.com/carlosh7/blender-mcp) | High activity | Most complete MCP (~223–248 tools). Explicit Antigravity / HTTP/SSE support. Modeling, materials, lighting, animation, physics, UV, rigging, VLM feedback. |
| [flavioflavioflavio/blender-mcp-antigravity](https://github.com/flavioflavioflavio/blender-mcp-antigravity) | Newer | Fusion of ahujasid + mezallastudio. ~30 tools tailored for Antigravity. |
| [JohanScheepers/Blender-to-Antigravity](https://github.com/JohanScheepers/Blender-to-Antigravity) | Newer | Blender 5.1+ ↔ Antigravity via MCP. Scene queries, Geometry Nodes auto-documentation, cleanup workflows. |
| [vamshicreates/image-to-blender](https://github.com/vamshicreates/image-to-blender) | Newer | Agent skill: turns reference images into editable Blender scenes. Explicit Antigravity install path (`.agents/skills/`). Auto-sets up MCP. |
| [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) | ~395 | Game-dev focused (image-to-3D, rigging). Explicit Antigravity install. |

## Quick Install for Antigravity

### arjun988 skill pack (recommended)
```bash
# One command (Node 18+)
npx --yes github:arjun988/blender-skills -- --agent antigravity

# Or lite pack
npx --yes github:arjun988/blender-skills -- --agent antigravity --pack lite

# Manual
mkdir -p .agents/skills
# copy .claude/skills/* into .agents/skills/
# Global: ~/.gemini/config/skills/
```

### MCP connection
1. Install `uv`
2. Install BlenderMCP addon inside Blender
3. In Blender sidebar (N) → BlenderMCP → Connect
4. Configure MCP in Antigravity (`~/.gemini/config/mcp_config.json` or project `.agents/mcp_config.json`)

Example config snippet for many servers:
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

1. **Connection:** `ahujasid/mcp-for-blender` or `carlosh7/blender-mcp` (most tools)
2. **Skills:** `arjun988/blender-skills` with `--agent antigravity` (full production pipeline)
3. **Tighter Antigravity focus:** Add `TumTechnic/Neo-blender-claude-plugin` or `mezallastudio/antigravity-blender-mcp`
4. **Image-to-scene:** `vamshicreates/image-to-blender`

All are open-source. Prefer high-star / actively maintained ones and review code before use.

**Tip:** After installing skills, restart Antigravity so it picks up the new `.agents/skills/` folders. Skills execute live inside Blender via the MCP connection.
