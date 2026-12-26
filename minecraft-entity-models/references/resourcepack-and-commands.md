# Plugins (Resource Packs) & Vanilla Commands (`Display` Entities)

Use this reference when building custom 3D entities **without client mods** — either via Paper/Spigot plugins (ModelEngine, BetterModel, custom item-model rigs) or pure vanilla commands/datapacks (`item_display`, `block_display`, `text_display`).

## 1. Plugin Resource-Pack Rigs (ModelEngine / BetterModel / Custom Bones)

How they work: each bone is a display entity (or legacy armor stand) displaying a custom item model (`custom_model_data` or 1.21.4+ `item_model` component) driven server-side by the plugin.

### Modeling Rules (Blockbench → Plugin)
- **Pivot accuracy is critical:** Keep bone pivots cleanly at joints; the plugin maps Blockbench group pivots to entity `transformation` offsets.
- **No vertex skinning on vanilla clients:** Smooth/organic looks come from overlapping beveled segments, layered tapered shapes, tight rotation spacing, and high-craft painted textures (fake AO, rim highlights, gradient shading).
- **Model size limits (vanilla item model JSON):** Traditional element bounds are `-16..32` on each axis. Split oversized boss parts into multiple bones or scale them up via entity `transformation.scale` while keeping item geometry compact inside the allowed box.
- **Use emissive / hit-box / mount bone conventions** expected by your plugin (e.g., `h_head`, `p_body`, `b_hitbox`, `mount`, `left_hand` — always verify the exact prefix table of the installed plugin version).
- **Watch entity count per mob:** Each bone = 1 tracked entity packet stream. Keep common mobs lean (`6–15` bones); reserve `25–60+` bones for bosses.

### Packet & Interpolation Hygiene
- Server ticks run at **20 TPS (50 ms/tick)**. Smoothness on the client relies entirely on `interpolation_duration` and `teleport_duration`.
- Send bone pose deltas rather than spamming unchanged transforms every tick for every player.
- Keep `view_range` tuned so distant mobs stop streaming bone packets when unseen.

## 2. Vanilla Commands / Datapacks (`item_display` & `block_display`)

Pure vanilla rigs work with zero plugins, using `transformation` matrices (or decomposed `translation`, `left_rotation`, `scale`, `right_rotation`).

### Crucial Origin Rule
- **`item_display`:** rotates/scales around **`[8, 8, 8]`** (center of the item model).
- **`block_display`:** rotates/scales around **`[0, 0, 0]`** (min corner of the block).
- For any limb that must swing from a joint using a custom resource pack item model, **shift the geometry inside the JSON so the joint sits at `[8, 8, 8]`**.
- For pure-command vanilla blocks/items (length `L`), compute the displaced center each keyframe:
  `translation = joint_pos + R_left * (0, -L/2, 0)`

### Smooth Keyframe Interpolation Recipe
1. **Always write `start_interpolation:0` together with `interpolation_duration:N` and `transformation:{...}`** whenever advancing to the next keyframe. Without `start_interpolation:0`, the client may not restart the interpolation timer cleanly.
2. **Match `interpolation_duration:N` to the exact tick interval between updates** (e.g., update every `2` or `3` ticks with `interpolation_duration:2` or `3`). Never overwrite `transformation` mid-interpolation unless intentionally interrupting.
3. **Move the root smoothly with `teleport_duration:1` or `2`** when translating/teleporting the anchor entity every tick.
4. **Quaternion hemisphere rule:** Every keyframe quaternion `[x, y, z, w]` must be normalized and satisfy `dot(q_prev, q_next) >= 0` so client slerp takes the short arc.
5. **Hierarchy caveat:** `Passengers` inherit the parent entity's **position only** — they do **not** inherit `transformation` rotation or scale. For multi-segment arms/tails/tentacles, compute forward kinematics (parent transform × child local transform) before writing each child's `transformation`, or use a generator script (Python/Animated Java/Blockbench exporter) to bake world/local keyframes into `.mcfunction` files.

### Vanilla Command Example (1 Keyframe Step)
```mcfunction
data merge entity @s {start_interpolation:0,interpolation_duration:3,transformation:{translation:[0.0f,1.2f,0.0f],left_rotation:[0.258819f,0.0f,0.0f,0.965926f],scale:[1.0f,1.0f,1.0f],right_rotation:[0.0f,0.0f,0.0f,1.0f]}}
```
*(Rotates `+30°` around local X while interpolating smoothly over 3 ticks.)*

### Performance & Readability Tips
- Use **scoreboard timers + macros or indexed frame functions** instead of massive chained `execute if` trees.
- Pre-bake static pose tables when possible; keep per-tick NBT merges minimal (only changed bones).
- Set `brightness` only for intentionally glowing/emissive parts (eyes, magic cores); otherwise leave default so the rig shades naturally with Minecraft light.
- Set `width` and `height` on display entities generously enough so parts do not cull early at the edge of the player's screen!
