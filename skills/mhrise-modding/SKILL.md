---
name: mhrise-modding
license: CC-BY-4.0
description: Build or troubleshoot Monster Hunter Rise and Sunbreak PC cosmetics. Use for weapons, Palico, Palamute, skin transfer, T-pose, layered clothing, clipping, Chain, LuaBoneSystem, BlendShape, materials, EFX, UVS, PFB, REFramework Lua, Wwise audio, action timing, load failures and Fluffy. 怪物猎人崛起、曙光的武器、随从猫、牙猎犬、狩猎笛音频、骨骼蒙皮、裙摆、里衬穿模、物理、表情、材质贴图、特效、动作、挂点、读档与打包排错。
---

# Rise and Sunbreak cosmetic mods

Use this entry for Rise cosmetic work. For a Wilds target, establish a separate target profile. Look for the equipment and build in the supplied records before choosing game-specific paths. Ask for missing information only when it affects the next decision. A scene-only fit can start without a game installation.

**Asset reminder.** Recommend local use within the creator's terms. Private sharing also needs permission. An MMD-only restriction can exclude even a personal game port. Anyone publishing a mod is responsible for checking and following the applicable terms. This guide's license covers no third-party assets.

With clips alone, mark the first visible fault and a good frame in the same attempt. Align logs by a recognizable transition. Video frames and animation frames may diverge.

## Choose a task

- For Palico, Palamute, buddy gear or riding, start with [Buddy cosmetics](references/buddies.md). For a hunting horn sound, shared media or a cut-off cue, open [Wwise routing](references/audio.md).

- For EFX, UVS, provider scope, missing visuals or crashes after an effect edit, open [Native effects](references/native-effects.md). For Lua timing, duplicated bursts, weapon anchors or screen overlays, open [Action effects](references/action-effects.md).

- For overlapping clothes, a changed silhouette, flashing patches or clipping, start with [Layered clothing](references/layered-clothing.md). Check intended layers at initial fitting, before selecting a physics fix.
- For flipping hair, stiff accessories, cloth motion or collision tuning, open [Chain and anchors](references/chain.md).
- For facial morphs, LuaBoneSystem mapping, double faces or load failures after adding expressions, open [Expression checks](references/expressions.md).

- For character binding, T-pose damage, distortion or motion limited to the wrong region, open [Rig and skin checks](references/rig-and-skin.md).
- For texture renames, channel packing, dark seams, transparency or MDF-related loading failures, open [Material checks](references/materials.md). Audit all slots even if the supplied evidence is only an inventory.
- For a weapon replacement, start below. Read the other topics only if the operation affects them.

## Start with the visible item

1. Match the displayed equipment or layered appearance to the effective model and prefab on this patch. List other items sharing the model. If the user requires one upgrade only, resolve that scope before editing a shared path.
2. Before ranking exports or deciding whether to package, open [Weapon appearance](references/weapon-appearance.md) and apply “Read back the exported files” even if the input is only a manifest. For a new build, start with target resolution in that guide. Preserve the original mechanism, motion, hit data and effects.
3. Identify the installed reader and writer. **Offline** Rise samples include `mesh.2109148288`, `mdf2.23`, `tex.28`, `pfb.17` and `chain.48`. Confirm internal versions and actual dependencies. Do not rename a foreign export to force the suffix.
4. The original [RE Mesh Editor project](https://github.com/NSACloud/RE-Mesh-Editor) has ended support. Check the exact local exporter or compatible fork for the intended format and Blender version. Verify one unchanged sample first. With only manifests, write a comparison check and mark mesh readback unavailable.

## Choose the next diagnostic

- Wrong appearance or only one pose changes — compare installed destinations, the active model alias, submesh visibility groups and any alternate state.
- Load failure — preserve the first failing stage, return to the known-good package and compare one asset class at a time. Inspect LOD references and every material dependency before blaming a particular field.
- Grip shifts only with custom armor — compare the same weapon on the original character and the replacement before changing hand bones.

## Scope and result

Use only authorized inputs. Write to a separate versioned staging directory. Keep original game resources, private work files and tools out of distribution. Do not install, launch, edit saves or publish without authorization. Respect game protections.

Report **Offline** checks, observed **Failure**, **Hypothesis** and **In-game** evidence separately. Name the equipment and build, shared paths, changed components, rollback and untested poses. A log confirms only the event it recorded. Reply in the user's language.

Original guide by Monster Hunter Modding Skills · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party assets and tools are outside this grant.
