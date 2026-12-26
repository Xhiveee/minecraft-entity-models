# Animation Craft & Visual QA Loop

AI agents frequently produce technically valid files that look **awkward, detached, stiff, floating, or backwards in game**. Use this reference both while authoring animations and when verifying models in Blockbench, Blender, or Minecraft.

## 1. Readability & Silhouette First

- **Scale check:** Place a player reference (`0.6` wide × `1.8` tall × `0.6` deep) next to the model. Verify door clearance, reach, head height, and riding/hitbox fit.
- **Silhouette test:** Inspect the model as a flat dark silhouette from **front, side, top, and 3/4 view**. A good creature reads clearly by outline alone (head vs torso vs limbs vs weapon/tail).
- **Front/back clarity:** Check that the head, eyes, posture, and facing arrow actually point toward the target engine's forward axis (`-Z` in Blockbench/EntityModel, `+Z` at `yaw=0` in world).
- **Color & contrast:** Avoid flat solid blocks of one color. Separate silhouette layers with value contrast (darker inner joints/underside, brighter upper planes/focal points like eyes, crests, weapons).

## 2. Animation Principles (Making It Feel Alive, Not Robotic)

1. **Idle is never frozen:** Add subtle, asynchronous breathing (chest expand + slight shoulder lift), slow weight shift, ear/tail twitch, or wing float. Offset phases so limbs don't move in creepy robotic unison.
2. **Walk / Trot / Run cycle checkpoints:**
   - **Contact:** heel/foot touches **`y = 0`** exactly (no hovering, no sinking into floor).
   - **Down (passing/weight):** body drops slightly as leg absorbs weight.
   - **Passing:** moving foot lifts clearly off the ground (`>= 0.1–0.25` blocks depending on creature size).
   - **Up (push-off):** body rises slightly as back foot drives forward.
   - **Quadrupeds:** use diagonal pairs (`FL + BR`, `FR + BL`) for a trot, or 4-beat offset for a heavy walk/stalk.
   - **Anti-ice-skating:** Match cycle speed to movement speed in blocks/second.
3. **Attacks & Actions need 3 clear beats:**
   - **Anticipation (wind-up):** pull back, coil, compress, lean opposite the strike (typically `20–35%` of clip).
   - **Impact (snappy strike):** fast easing into the hit frame (`1–3` ticks), widest silhouette, clear follow-through past the target.
   - **Recovery:** slower settle back to idle with slight overshoot/dampening.
4. **Overlapping action & follow-through:** Hips/torso lead; head, tail, capes, hair, ears, and tentacles **lag behind by 1–4 frames** and overshoot slightly when stopping.
5. **Arcs, not straight lines:** Limbs travel along smooth curves. If a bone moves in a stiff straight line between two poses, add a mid-keyframe or adjust easing.

## 3. Non-Vanilla / Stylized / Complex Creatures

Do **not** force vanilla Minecraft stiffness onto a creature when the user asked for something expressive or non-vanilla:
- **Multi-jointed limbs / quadrupeds / spiders:** use 2–3 bone segments per leg (hip → knee → ankle/foot) so knees bend naturally instead of swinging like wooden pegs.
- **Heavy bosses:** exaggerate anticipation, slow rise/heavy slam timing, brief impact hold (`hitstop`), ground-hugging weight, and secondary chain lag.
- **Fluid/magical/alien creatures:** layer slow figure-8 floating paths, counter-rotating rings, breathing scale pulses (on leaf geometry!), or morph targets.

## 4. Mandatory Visual QA Checklist

Before reporting a model or animation as done, inspect it in **Blockbench, Blender, or Minecraft** (screenshots/renders/viewports) and verify every item:

- [ ] **Facing:** Model walks/looks **forward**, not sideways or backwards.
- [ ] **Ground contact:** Neutral pose and walk-cycle contact frames sit on `y = 0` without floating or sinking.
- [ ] **Joint pivots:** Rotate each limb/head/jaw individually — nothing spins in place off-center or detaches from its socket.
- [ ] **No extreme clipping:** At attack wind-up, crouch, and max walk stride, limbs do not slice through the torso or each other unintentionally.
- [ ] **No Z-fighting / hollow seams:** No flickering coplanar faces; bent joints stay closed with overlaps or skinning.
- [ ] **Scale vs player:** Proportions match intent next to a `1.8`-block player.
- [ ] **Smoothness:** In-game motion has no 20 TPS stutter, no quaternion 360° flips, no snapping between states.
- [ ] **Culling & hitboxes:** Nothing vanishes when the camera turns slightly near screen edges; boss sub-parts match intended hitboxes.

> If you cannot launch the game or inspect a screenshot in the current environment, **explicitly tell the user** which visual checks remain unverified and give them exact steps (e.g., render front/side/3/4 angles or run `/summon` test keyframes) to spot defects quickly.
