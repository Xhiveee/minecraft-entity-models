# Java Mods: Vanilla `EntityModel`, GeckoLib & AzureLib

Use this reference when targeting Minecraft Java Edition mods (NeoForge / Fabric) with vanilla model classes or standard animation libraries.

## 1. Vanilla `EntityModel` / `LayerDefinition` / `KeyframeAnimations`

Best when you want **zero extra dependencies**, clean box-based creatures, or tight vanilla integration.

### Modeling & Export Rules
- Build in **Blockbench → Modded Entity** (for Mojang/NeoForge/Fabric `LayerDefinition`).
- Check generated `PartPose.offset(px, py, pz)` values:
  - Root/body parts live near `y = 12..24` (`24` = ground).
  - Child offsets are **relative to parent pivot**, not world origin.
- **Avoid rigid seams:** When a knee, elbow, or neck bends, overlap the child cube slightly into the parent socket (`1–2 px`) or use tapered/rounded caps so outer edges never show hollow gaps.
- **Cube inflate (`new CubeDeformation(f)`):** Use small positive values (`0.05F–0.25F`) for layered cloth, armor, fur tufts, or eyelids to prevent Z-fighting.

### Animation Rules (1.20+ / 1.21+ / 26.x)
- Prefer `AnimationDefinition` + `KeyframeAnimations` (or Blockbench Java Animation export) over hand-coded `Mth.sin(...)` spaghetti for authored actions (attacks, roars, transformations, emotes).
- **Reset pose before applying layered animations** (`root().getAllParts().forEach(ModelPart::resetPose)`), then apply base locomotion, additive look-at (`head.xRot` / `head.yRot`), and action overlays in a deterministic order.
- **Never animate in `tick()` without `partialTick` interpolation.** Renderers call `setupAnim` using `ageInTicks = entity.tickCount + partialTick` so motion stays smooth at 60–240 Hz instead of stuttering at 20 TPS.
- **Remember culling & hitboxes:**
  - `EntityDimensions` defines collision/attack hitbox, NOT visual size.
  - For wide wings, long tails, or bosses, override the renderer's culling box (`getBoundingBoxForCulling` / render-state bounds) so the model does not pop out when the center leaves the camera frustum.
  - For multi-part bosses, add real sub-hitboxes (`PartEntity` / server-synced hitbox parts) tied to bone world positions.

### Modern Render-State Separation (1.21.2+ / 26.x)
- Extract all animation timestamps, `AnimationState` progress, head yaw/pitch, and custom flags into the `EntityRenderState` inside `extractRenderState(...)`.
- Never read mutable entity fields directly inside `setupAnim(renderState)` or `render(...)`.

## 2. GeckoLib / AzureLib (`.geo.json` + `.animation.json`)

Best when you want **keyframed bone rigs, easing curves, Molang expressions, and Blockbench round-tripping** without writing a custom skeletal engine.

### Setup & Rigging Rules
- Author in Blockbench using the **GeckoLib Animated Model** plugin format.
- **Every animated node must be a bone (group), not a loose cube.** Loose cubes cannot be keyframed or fetched as bone handles for attachment points (weapons, particles, glowing eyes).
- **Name locator/attachment bones explicitly** (e.g., `right_hand_item`, `muzzle_fx`, `saddle_seat`) so code can read their world/model matrix cleanly.
- **Double-check texture size & UV mode:** `texture_width` and `texture_height` in `.geo.json` must match the actual PNG dimensions; mismatched sizes stretch or scramble UVs. For non-vanilla shapes, planes, or thin fins, prefer **per-face UV** over box UV.
- **Hollow/thin geometry (wings, capes, fins, banners):** either give cubes `0` thickness on one axis (single quad, watch backface culling) or thickness `0.1–0.5 px` with matched textures. Set the appropriate cutout/translucent render type in the renderer.

### Animation Controllers & Blending
- Split concerns across **separate controllers**:
  1. `locomotion` (idle / walk / run / swim / fly) — continuous looping.
  2. `action` (attack / cast / roar / stagger) — triggered one-shots with priority over lower layers.
  3. `additive` (breathing, tail sway, wing flutter, hit twitch) — subtle secondary motion.
- Always configure **transition ticks** (`transitionLength` / blend time, typically `3–6` ticks for locomotion, `1–3` ticks for crisp attack wind-ups) so states never snap.
- **Match animation playback speed** to real movement velocity (`limbSwing` / horizontal speed) so feet don't ice-skate on the ground.

### Common Library Pitfalls
- **Inverted animations after re-export:** Mixing Bedrock and GeckoLib export settings in Blockbench flips bone rotation signs. Keep one `.bbmodel` format per asset.
- **Missing emissive / transparent layers:** Don't bake glowing eyes into a solid opaque pass — use a dedicated emissive layer / auto-glow texture (`*_glowmask.png` or custom render layer).
- **Heavy bone counts on crowds:** If spawning 50+ copies of a mob, keep bone hierarchies shallow and avoid complex per-frame Molang scripts across hundreds of bones.
