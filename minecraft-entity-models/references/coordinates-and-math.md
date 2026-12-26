# Coordinates, Pivots & Math

Reference for eliminating flipped models, inverted rotations, wrong ground height, and drifting pivots when moving between Blender, Blockbench, glTF/GLB, Minecraft Java renderers, and Display Entities.

## 1. Handedness & Renderer Flip (`LivingEntityRenderer`)

In Java Edition, `LivingEntityRenderer` transforms model space to world space roughly as:
1. Rotate around Y by `180° - bodyYaw`
2. Apply `scale(-1.0F, -1.0F, 1.0F)` (flips both **X** and **Y**)
3. Translate `(0.0F, -1.501F, 0.0F)` (shifts `y = 24 px = 1.5` blocks down to ground `y = 0`)

Consequences for vanilla `LayerDefinition` / `ModelPart`:
- **`+Y` points DOWN.** Ground is **`y = 24.0F`**, waist/origin `0` is `1.5` blocks above ground.
- **`1.0F` = `1 px` = `1/16` block (`0.0625`).**
- **Entity faces `-Z`** in local model space (`+Z` is the back).
- **`+X` is the entity's LEFT** (matching Mojang's `PlayerModel`: `left_arm` at `+5.0F`, `right_arm` at `-5.0F`).
- Because two axes (`X` and `Y`) are negated, the basis stays **right-handed**, but vertical/horizontal intuition flips compared to world space.

> **Sanity check:** Before rigging a complex creature, place one tiny marker box on the **entity's right** (`-X` in `EntityModel`, `-X` in world facing `+Z`), one on the **nose** (`-Z` in `EntityModel`, `+Z` in world), and render in game.

## 2. Blender (`Z-up`) ↔ Minecraft World (`Y-up`) ↔ `.glb`

Assume Blender models are built with **1 unit = 1 block**, feet at **`Z = 0`**, facing **`-Y_blender`** (Blender's standard "Front" orthographic view):

- **Position:** `(X_mc, Y_mc, Z_mc) = (X_b, Z_b, -Y_b)`
- **Quaternion:** `(qx, qy, qz, qw)_mc = (qx, qz, -qy, qw)_b`
- **If modeled facing `+Y_blender` instead:** add a `180°` Y rotation → `(-X_b, Z_b, Y_b)`.
- **Blender glTF 2.0 (`.glb`) export:** leave **`+Y Up`** enabled (default). Blender automatically applies the `-90°` X-axis conversion so the exported `.glb` is already in Y-up space. Double-applying a Z-up→Y-up matrix in your Java loader will lay the entity flat on its face.

## 3. Blockbench & `.geo.json` / `.animation.json`

- **Scale:** `16` Blockbench units = `1` Minecraft block.
- **Ground:** `y = 0` (`pivot: [0, 0, 0]` is on the floor between the feet).
- **Cube placement:** `origin` is the **min corner** `[x, y, z]`; `size` extends in `+X, +Y, +Z`.
- **Rotation sign differences** across exporters are the #1 source of broken rigs:
  - Always check the exporter format (`Java Entity`, `Modded Entity`, `GeckoLib Animated Model`, `Bedrock Entity`, `glTF`).
  - Export **one test keyframe** (`+30°` on X, Y, Z separately) and confirm which way the limb swings in the target engine before authoring full animations.
- **Avoid Z-fighting:** When two coplanar boxes overlap (e.g., armor, jaw plates, eyelids, feathers), inflate the outer part by `+0.01` to `+0.25` px (or offset along the surface normal) instead of leaving faces flush.

## 4. Rotation Order, Gimbal Lock & Quaternion Hemispheres

- **Euler order matters.** `ModelPart` applies `Z → Y → X` intrinsically (`xRot`, `yRot`, `zRot` in radians). If your rig bends sharply on two axes simultaneously (e.g., shoulders, wings, tentacles, tails), author or bake in **quaternions** to avoid gimbal lock.
- **Quaternion double-cover (`q` and `-q` represent the same rotation).** Before slerping between consecutive keyframes `q_k` and `q_{k+1}`, enforce:
  ```java
  if (q0.dot(q1) < 0f) {
      q1.negate();
  }
  ```
  Skipping this causes a limb or tentacle segment to suddenly snap `360°` the long way around mid-animation.
- **Always normalize** interpolated quaternions before building matrices or sending `transformation` NBT.

## 5. Non-Uniform Scale Trap

Non-uniform scaling (e.g., `scale = [1.0, 2.0, 0.5]`) on a **parent bone**:
- Shears child rotations when children are rotated relative to the parent.
- Corrupts surface normals for lighting unless transformed by the inverse-transpose normal matrix `mat3(transpose(inverse(model)))`.

**Rule:** Keep parent/joint bones uniformly scaled (`[s, s, s]`). Apply squash-and-stretch or non-uniform scaling only on **leaf** visual nodes (or compensate with a proper normal matrix in custom shaders).

## 6. Display Entity Pivot Origins (`item_display` vs `block_display`)

- **`item_display`:** `transformation` (`T * R_left * S * R_right`) rotates/scales around **`(0, 0, 0)`**, which maps to the **center** of the item model (`[8, 8, 8]` in `0..16` item space).
- **`block_display`:** `transformation` rotates/scales around the **min corner** **`[0, 0, 0]`** (`-0.5, -0.5, -0.5` relative to block center), NOT the center.
- **Fix for custom item-model bones:** shift the cube geometry inside the item JSON so the **joint pivot sits at `[8, 8, 8]`**. Then `left_rotation` swings cleanly from the joint with a fixed `translation`.
- **Fallback for centered vanilla item of length `L`:** offset translation per keyframe:
  `translation = joint_pos + R_left * (0, -L/2, 0)`
  Keep angle steps small (≤ `20°`) because linear `translation` interpolation chords inside a circular arc.
