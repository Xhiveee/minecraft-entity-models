# Custom Renderers, No-Library Engines & `.glb`/glTF Pipelines

Use this reference when a mod builds **its own rendering/animation pipeline** (no GeckoLib/AzureLib), uses **arbitrary non-vanilla 3D formats** (`.glb`, glTF 2.0, OBJ, custom binary), or renders **organic/skinned/high-detail creatures**.

## 1. When to Choose a Custom / `.glb` Pipeline

Pick this over cube-based libraries when the user wants:
- True **skeletal vertex skinning** (smooth elbows, organic tentacles, cloth, faces, muscles with zero cube seams).
- **Morph targets / blend shapes** (facial expressions, breathing chests, inflating sacs, transformation).
- **Rich Blender authoring** (IK rigs baked to FK, complex constraints, sculpted silhouettes, PBR-ish stylized textures).
- **Full runtime control** (IK foot placement, procedural spine bending, look-at aiming, spring physics, GPU instancing).

## 2. Blender → `.glb` Export Checklist

1. **Apply scale** (`Ctrl+A → Scale`), keep origin at `(0, 0, 0)` between feet on `Z = 0`, facing **`-Y_blender`** (`+Y Up` enabled on export).
2. **Triangulate or let glTF triangulate consistently** (avoid n-gons on deforming joints).
3. **Limit bone weights per vertex to 4** (`JOINTS_0` / `WEIGHTS_0` vec4) and **normalize weights** — Minecraft/OpenGL GPU skinning shaders assume max 4 influences per vertex.
4. **Bake constraints & IK to FK** before export. glTF does **not** carry Blender IK solvers, drivers, or modifiers.
5. **Sample animations** (24–60 FPS bake, then optionally prune redundant linear keys) with quaternion rotation channels.
6. **Verify textures are packed** into the `.glb` (or placed at known resource-pack paths) with power-of-two dimensions (`256`, `512`, `1024`, etc.) and clean alpha bleed margins so mipmaps don't create black halos on cutout edges.
7. **Target sensible budgets:**
   - Common mob: `300–2,500` tris, `15–40` bones, `256–512 px` texture.
   - Hero creature / boss: `2,500–15,000+` tris, `40–100` bones, `512–1024 px` texture (higher only if few exist at once).

## 3. Minimal Custom Runtime Architecture

Keep the runtime modular so bugs stay local:

1. **Asset Layer:** Parse `.glb` (JSON chunk + BIN chunk), build meshes (positions, normals, UVs, joint indices, weights), node hierarchy, inverse bind matrices (`IBM`), and animation clips (`sampler` + `channel` with `STEP`/`LINEAR`/`CUBICSPLINE`).
2. **Pose Evaluation (`evaluate(clip, timeSeconds)`):**
   - Interpolate translation/scale with `lerp`, rotation with **`slerp`** (shortest hemisphere: negate if `dot < 0`).
   - Blend two clips cleanly: `blendPose(poseA, poseB, alpha)` per bone.
   - Layer additive/procedural offsets (head look-at, spine turn, ground-clamped tentacle sway, spring lag) **after** clip sampling.
3. **Global Matrix Pass:** Walk parent → child: `global[i] = global[parent] * local[i]`.
4. **Skinning Matrix Pass:** `skin[i] = global[i] * inverseBindMatrix[i]`.
   - **CPU skinning:** Simple and compatible with Minecraft's standard `RenderType` / `BufferBuilder` pipeline (great for moderate vertex counts).
   - **GPU skinning:** Upload `skin[]` uniform array to a custom vertex shader (essential for high-poly bosses or many skinned entities).
5. **Lighting & Normals:** Transform normals by the **inverse-transpose upper 3×3** of the skin/model matrix, normalize, and pass Minecraft's block/sky light (`packedLight`) and overlay (`packedOverlay` for red hurt flash / white creeper flash).

## 4. Integrating Properly with Minecraft Visuals

Even a non-vanilla `.glb` model should feel **grounded inside Minecraft**:
- **Match world lighting:** Sample block light + sky light from the entity's position (don't render unlit fullbright unless intentionally emissive).
- **Support hurt flash & death tint** via `packedOverlay` / shader uniform.
- **Avoid invisible culling:** Expand `getBoundingBoxForCulling` to enclose the **maximum animated reach** (e.g., swept wings, lunging claws, raised tentacles).
- **Check transparency sorting:** Opaque body pass first, cutout feathers/hair second, translucent slime/ghost/energy VFX last with depth write disabled where appropriate.
- **Frame-rate independence:** Drive animation clock with `deltaSeconds` (from `partialTick` or frame delta clamped to `<= 0.1s` so tab-outs don't teleport animations).

## 5. Multi-Jointed Organic Chains (Tails, Tentacles, Necks, Capes)

- **Follow-through wave:** Offset phase progressively down the chain: `phase = t * speed - i * delay`, and **dampen amplitude near the root** (`amp * (i / count)^p`) so the base never clips into the torso.
- **Ground clamping:** After FK evaluation, clamp tip/segment world `Y >= groundY + radius` so tentacles and tails rest/slide on terrain instead of sinking through blocks.
- **Distance constraints (Verlet/FABRIK/spring chains):** Great for loose ropes, cloth, whiskers, and organic tendrils reacting naturally to boss acceleration and turns.
