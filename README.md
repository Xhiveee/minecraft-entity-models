# minecraft-entity-models

A compact AI agent skill for designing, rigging, converting, animating, and debugging 3D Minecraft entity models and animations — without limiting creativity to vanilla cube-only conventions.

Designed as a **companion skill** to [Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills), and fully usable **standalone**.

## What It Covers

- **Coordinate systems, pivots & math** — Minecraft Java (`EntityModel` / `LayerDefinition` flips), Blockbench, Blender (`Z-up`), glTF/`.glb` (`Y-up`), quaternion hemisphere rules, non-uniform scale traps, and `item_display` vs `block_display` origins.
- **Java mods (libraries & vanilla)** — Vanilla `EntityModel` / `KeyframeAnimations` / `EntityRenderState`, GeckoLib, and AzureLib (`.geo.json`, `.animation.json`, controllers, blending, culling, multi-part hitboxes).
- **Custom engines & `.glb`/glTF** — No-library Java renderers, skeletal vertex skinning, Blender → `.glb` export checklist, morph targets, procedural waves, and ground clamping.
- **Plugins & vanilla commands** — Resource-pack bone rigs (`ModelEngine`, `BetterModel`, custom item models) and pure vanilla `item_display` / `block_display` keyframe interpolation.
- **Animation craft & visual QA** — Silhouette readability, player-scale checks, arcs, anticipation/follow-through, contact frames, and an inspection checklist for Blockbench, Blender, and in-game verification.

## Structure

```text
minecraft-entity-models/
├── SKILL.md
└── references/
    ├── coordinates-and-math.md
    ├── mod-libraries-and-vanilla.md
    ├── custom-engine-and-glb.md
    ├── resourcepack-and-commands.md
    └── animation-and-visual-qa.md
```

## Install

Copy `minecraft-entity-models/` into your agent's skills directory (for example, `~/.agents/skills/` or `~/.claude/skills/`):

```bash
git clone https://github.com/Xhiveee/minecraft-entity-models.git
cp -r minecraft-entity-models/minecraft-entity-models ~/.agents/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/Xhiveee/minecraft-entity-models.git
Copy-Item -Recurse .\minecraft-entity-models\minecraft-entity-models "$HOME\.agents\skills\"
```

## Related Skills

- [Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills) — 13 companion skills covering modding, resource packs, commands, datapacks, testing, worldgen, server ops, and more.

## License

[MIT](LICENSE)
