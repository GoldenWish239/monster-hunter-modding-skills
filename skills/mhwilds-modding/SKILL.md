---
name: mhwilds-modding
license: CC-BY-4.0
description: Build or diagnose Monster Hunter Wilds PC cosmetics. Use for NPCs, Palico, Seikret, weapons, LODs, streaming, rigging, weights, Chain2, BlendShape, ShapeKeySystem, dye, EFX, UVS, PFB, REFramework Lua, audio, counter timing, glow, trails and Fluffy. 怪物猎人荒野 NPC 换装、随从猫、鹭鹰龙、武器、远景、骨骼蒙皮、脚陷地、物理、表情、材质染色、特效、反击、音效、发光、轨迹与脚本排错。
---

# Wilds cosmetic mods

Confirm the game and installed update. Use a new staging directory and only inputs the user may adapt. Keep artist sources, game references and reports separate. Preserve combat data, motion and unrelated effects and sounds.

**Asset reminder.** Recommend local use within the creator's terms. Private sharing also needs permission. An MMD-only restriction can exclude even a personal game port. Anyone publishing a mod is responsible for checking and following the applicable terms. This guide's license covers no third-party assets.

## Route the task

With clips alone, start from the visible symptom. Mark a repeatable event and align any logs to that attempt. Keep uncertain frame offsets explicit.

For NPC costumes or shared faces, open [NPC scope](references/npc.md). For Palico, Seikret, saddles and rider clearance, open [Companions and mounts](references/companions.md). For a sound cue, playback timing or mix recovery, open [Runtime audio](references/audio.md).

For provider scope, EFX groups, sprite atlases, arrows that rotate with the camera or a partial native effect open [Native effects](references/native-effects.md). For Lua, action timing, counters, glow or trails open [Action effects](references/action-effects.md). For a timed weapon effect resolve both the visual route and the event before editing.

For flipping hair, cloth motion, collision presets or chain direction, open [Chain2 checks](references/chain2.md) first. For a face, blink, dialogue, missing morph or scene transition, open [ShapeKeySystem and expressions](references/expressions.md).

For a rig, foot contact, accessory or pose problem, first open [Rig and skin checks](references/rig-and-skin.md). For a scene-only task follow its donor comparison and independent pose tests. Skip equipment lookup when no game change is requested.

For texture paths, packed maps, unusual gloss, dye or dark surfaces, open [Material and texture diagnosis](references/materials.md). Trace the actual shader and material before choosing a channel interpretation.

For a weapon replacement or export review, follow this sequence.

1. Resolve the displayed item and its appearance override to the model and its users. If the user requires an exclusive change, verify an independent target before writing.
2. Before diagnosing distance changes or judging package readiness, open [Weapon appearance](references/weapon-appearance.md) and apply “Find the actual target” and “Make the offline check falsifiable” to the available records. Use the fitting and staging sections when building.
3. **Offline** samples include `mesh.241111606`, `mdf2.45`, `tex.241106027`, `pfb.18` and `chain2.14`. Select tools by the actual file and internal format. A Rise Chain writer does not establish Wilds Chain2 support.
4. Probe the local Blender importer and exporter on a no-edit copy. The original [RE Mesh Editor project](https://github.com/NSACloud/RE-Mesh-Editor) has ended support. Verify the installed fork and target revision. If conversion is unavailable, inspect authorized inventories and write a comparison check for the available data. Document missing native checks.

## Read the symptom

- Fine in close-up, wrong at distance — inspect stream references and each LOD and material transition.
- Correct in hand, wrong on the mount — separate sheath parenting, alternate model, storage offsets and animation before changing geometry.
- Works for one upgrade but affects others — walk reverse references, including layered appearances.
- Invisible or stretched — compare part origins, complete transforms, deform mapping, bounds and visibility before editing textures.

## Finish

Report the version, affected items, exact changes, evidence, rollback and remaining test views in the user's language. Mark **Offline**, **In-game**, **Failure** or **Hypothesis** per finding. Distinguish logs from visible results. Keep tests local and reversible. Keep game resources out of distribution. Respect game protections. Leave installation, game controls and publication to the user unless specifically authorized.

Original guide by Monster Hunter Modding Skills · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party assets and tools are outside this grant.
