---
name: minecraft-entity-models
description: "Use when designing, rigging, converting, animating, debugging, or rendering 3D Minecraft entity models across Java mods (vanilla EntityModel, GeckoLib, AzureLib, custom .glb/glTF renderers), resource-pack plugin rigs (ModelEngine, BetterModel, custom item models), or vanilla command rigs (item_display, block_display). Trigger on misaligned pivots, flipped axes/facing, broken animations, clipping, Z-fighting, floating feet, 20 TPS stutter, culling pop-out, or requests for complex non-vanilla creatures."
---

# Minecraft Entity Models & Animations

Author, rig, animate, and debug 3D Minecraft entity models and animations **without assuming vanilla cube limits**. The same workflow covers voxel/box rigs and complex, organic, multi-jointed, or `.glb`/glTF assets delivered through Java mods, plugin resource packs, or vanilla commands.

## Routing Boundaries
- `Use when`: the task involves 3D entity geometry, bone hierarchies, pivots, UV/texel density, rotation/coordinate math, skeletal or keyframe animations, procedural motion, `.bbmodel`/`.geo.json`/`.animation.json`/`.glb`, custom renderers, or `item_display`/`block_display` rigs.
- `Do not use when`: the task is only pack metadata, sounds, fonts, GUI sprites, or simple block/item textures (`minecraft-resource-pack`), or non-visual loader/gameplay code (`minecraft-modding`, `minecraft-plugin-dev`).

---

## Choose the Delivery Path First

Load **only** the reference file that matches the target path — never mix conventions from two paths.

| Target path | Load |
|---|---|
| Axes, pivots, signs, Blender/Blockbench/MC/glTF conversions | [coordinates-and-math.md](references/coordinates-and-math.md) |
| Java mods: vanilla `EntityModel`/`LayerDefinition`/`KeyframeAnimations`, GeckoLib, AzureLib | [mod-libraries-and-vanilla.md](references/mod-libraries-and-vanilla.md) |
| Java mods: no animation library, custom renderer/engine, `.glb`/glTF/OBJ, skinning, blend trees | [custom-engine-and-glb.md](references/custom-engine-and-glb.md) |
| Plugins (Paper/Spigot) via resource packs (`ModelEngine`/`BetterModel`/item bones) or vanilla commands (`item_display`/`block_display`) | [resourcepack-and-commands.md](references/resourcepack-and-commands.md) |
| Motion quality, non-vanilla rigs, Blockbench/Blender/in-game visual QA checklist | [animation-and-visual-qa.md](references/animation-and-visual-qa.md) |

---

## Core Invariants (Apply to Every Pipeline)

1. **One canonical reference frame per pipeline.** Write down the active coordinate system (`up`, `forward`, `unit`, `ground_y`, `handedness`) before authoring a single bone or keyframe.
2. **Pivots live at joints, never at mesh centers.** A leg swings from its hip, a jaw from its hinge, a tail segment from its base socket. Never compensate for a wrong pivot with ad-hoc animation offsets unless the target API forces it (e.g. centered `block_display` fallback).
3. **Ground contact is `y = 0` in world space.** Check feet/wheels/base at neutral pose and every walk-cycle contact frame.
4. **Never constrain creativity to vanilla boxes.** Use layered shells, smooth curves, arbitrary `.glb` meshes, IK/FK, secondary motion, spring bones, morph targets, or multi-bone chains whenever the concept calls for it — just respect the target renderer's real limits (draw calls, vertex skinning, culling AABB, texture resolution, tick interpolation).
5. **Scale against the player (`0.6 × 1.8 × 0.6` blocks).** Always compare silhouettes and reach in blocks (not arbitrary Blender meters or Blockbench pixels) before finalizing proportions.
6. **Verify visually, never by math alone.** Inspect orthographic front/side/top + 3/4 views and keyframe extremes (contact, passing, recoil, attack impact) in Blockbench, Blender, or in-game screenshots before declaring a model or animation finished.

---

## Quick Coordinate Cheat Sheet

| Space | Up | Entity Front | Unit | Ground `y` | Rotation |
|---|---|---|---|---|---|
| **Minecraft World (Java)** | `+Y` | `+Z` at `yaw=0` | `1` block | `y = 0` | Right-handed; `yaw` CW from above |
| **Vanilla `EntityModel` (`LayerDefinition`)** | `-Y` (`+Y` down) | `-Z` (after renderer flip) | `1 px = 1/16` block | `y = 24` | Radians, `xRot`/`yRot`/`zRot` |
| **GeckoLib / Bedrock `.geo.json`** | `+Y` | `-Z` | `1 px = 1/16` block | `y = 0` | Degrees (note axis sign flips in ref) |
| **Blockbench (Java Entity / Modded)** | `+Y` | `-Z` (preview "North") | `1 px = 1/16` block | `y = 0` | Degrees |
| **Blender** | `+Z` | `-Y` (recommended) | `1 m = 1` block | `z = 0` | Right-handed, radians internally |
| **glTF / `.glb`** | `+Y` | `+Z` (match MC exporter) | `1 m = 1` block | `y = 0` | Right-handed, quaternions `[x,y,z,w]` |
| **`item_display`** | `+Y` | Model `+Z` (`yaw=0`) | `1` block | Entity `y` | Origin = **center** `[8,8,8]` |
| **`block_display`** | `+Y` | Model `+Z` (`yaw=0`) | `1` block | Entity `y` | Origin = **corner** `[0,0,0]` |

> When in doubt, verify with a tiny asymmetric test rig (e.g. a colored cone pointing forward and a longer arm on the entity's left) in the actual target renderer before authoring the real creature.
