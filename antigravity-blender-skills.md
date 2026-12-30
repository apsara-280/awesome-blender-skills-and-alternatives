# Blender Skills & MCP for Antigravity

Antigravity (Google’s agent IDE) can use Blender skills and MCP servers. Here are the best free/trusted options found.

## Best Overall (Works with Antigravity)

| Repo | Stars (approx) | Notes for Antigravity |
|------|----------------|-----------------------|
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | ~10.3k | Explicit support. Install with `--agent antigravity` or copy skills to `.agents/skills/` or `~/.gemini/config/skills/`. 94+ specialist skills (modeling, materials, lighting, animation, export). |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | ~8.4k | Professional 28 skills for Blender 5.x. Works with coding agents; copy to Antigravity skills folder. |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | ~42.5k | Community standard MCP. Works with Antigravity as the connection layer. |

## Antigravity-Specific / Optimized

| Repo | Stars | Description |
|------|-------|-------------|
| [TumTechnic/Neo-blender-claude-plugin](https://github.com/TumTechnic/Neo-blender-claude-plugin) | Low (newer) | Full Antigravity support. 8 specialist skills (Geometry Nodes, Shaders, Rigging, bpy, etc.) designed for Antigravity’s MCP. |
| [mezallastudio/antigravity-blender-mcp](https://github.com/mezallastudio/antigravity-blender-mcp) | ~86 | MCP server optimized for Antigravity IDE + Gemini 3 Pro. Tools for primitives, materials, export, etc. |
| [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) | ~395 | Game-dev focused skills (image-to-3D, rigging). Explicit Antigravity install command. |
| [JohanScheepers/Blender-to-Antigravity](https://github.com/JohanScheepers/Blender-to-Antigravity) | Newer | Connect Blender 5.1+ to Antigravity via MCP for scene queries and Geometry Nodes docs. |

## Quick Install for Antigravity (arjun988 pack)

```bash
# From project or globally
npx --yes github:arjun988/blender-skills -- --agent antigravity

# Or manual copy
mkdir -p .agents/skills
# copy skill folders into .agents/skills/
# Global: ~/.gemini/config/skills/
```

Then connect `mcp-for-blender` so skills can execute live inside Blender.

## Recommended Stack for Antigravity
1. Install `mcp-for-blender` (the connection)
2. Install `arjun988/blender-skills` with `--agent antigravity` (or Neo-blender-claude-plugin for tighter Antigravity focus)
3. Optionally add game-specific skills if needed

All are open-source. Prefer high-star ones and review before use.
