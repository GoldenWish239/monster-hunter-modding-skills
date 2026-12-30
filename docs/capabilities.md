# Capabilities and evidence · 能力与验证范围

[English overview](../README.md) · [中文简介](../README.zh-CN.md)

The exercises use original practice assets. Field observations are identified separately. Separate game-specific guides also describe historical observations on individual equipment and builds. Those observations cannot establish that another user's installation will work.

练习使用自制样本，实机观察另作标注。专题中的历史实机经验只适用于当时的装备、版本与场景。本表不据此承诺其他安装环境的表现。

| Task · 任务 | Observed · 已验证 | Open · 未验证 |
|---|---|---|
| Skill discovery · 技能发现 | Codex CLI 0.180.0-alpha.5.1 listed each project skill on its own and all three together in separate test directories. All four scans reported zero errors. | Automatic choice by a live model, desktop UI and other clients |
| Independent use · 独立试用 | Fresh-context agents chose relevant topics and wrote local checks for synthetic faults. | Fully sandboxed evaluation, unknown client permissions and all prompt variations |
| Mixed batches · 混合批次 | A Rise fixture audit isolated one UV-only change and rejected a palette reorder, a mismatched internal format and a damaged inverse bind. A renamed batch passed the same selection test. | Real item mapping, atlas appearance and other binary profiles |
| Screen cues · 屏幕提示 | Revised screen effects displayed in both games after initial visibility and legibility failures. | Original Rise failure cause, operation without the optional plugin on that build, individual visual details, per-action accuracy and frame cost |
| Geometry · 几何装配 | A two-level blade and sheath were aligned. A distant-level lining defect was corrected. Both levels had zero detected intersections on readback. | Real weapon pivots, animation, level switching during motion and mounted storage |
| Static MESH · 静态网格 | Separate Rise and Wilds exports preserved 18 material submeshes and 9,252 triangles in a paired test. | Real target layouts, game loading and live rendering |
| [Clothing layers · 服装分层](../skills/mhrise-modding/references/layered-clothing.md) | Reopened original Blender strips with four shape-key states. A section test distinguished a crossing, an entirely displaced lining and allowed seam contact even when body checks stayed clear. | Correspondence across arbitrary folds, live physics and in-game visibility |
| Rig and skin · 骨架蒙皮 | Both format samples preserved reference bind transforms and three weighted joints. A swapped palette failed the posed test. An independent Blender repair corrected two adjacent straps. | Live skeleton drivers, cloth simulation and target-specific rig limits |
| MDF and TEX · 材质贴图 | Two materials and three RGBA8 textures per game, with five mip levels each, passed the tested readbacks. Negative controls detected stale bindings, version, color-space and channel errors. | Real shader templates, block-compressed textures, external stream pairing and game lighting |
| Package review · 压缩包 | An offline comparison of three material archives detected a broken reference, duplicate destination and mislabeled mask. | Manager UI, installation, dependency choices, uninstall and a complete material replacement package |
| Chain and Chain2 · 物理链 | Two groups, seven nodes and two colliders per format survived read, write and byte comparison. Five semantic errors per format were detected. A separate two-body Wilds exercise distinguished compatible and incompatible direction edits. | Game solver, collision response, links, wind, untested auxiliary records and actual garments |
| BlendShape · 形态键 | Two asymmetric keys on a single-LOD static mesh per game survived export and import, including UV splits. Exchanging name indices was detected in both. | Animated skin with shapes, custom normals, multiple LODs, live LuaBoneSystem or ShapeKeySystem playback |
| Scene recovery · 场景恢复 | A simulated Wilds companion controller passed offline event replays covering loading, multiple actors, manual control, duplicate frames, changed layouts and object reuse. | Runtime hook order, source signals, visual recovery and root cause on a real install |
| Native effects · 原生特效 | Synthetic Sunbreak and Wilds EFX groups, child references and life ranges were written and read. A decoded Rise provider audit selected the only qualifying overlay out of six. | Native PFB serialization in this test, real provider binding, complete emitter coverage and in-game rendering |
| Sprite references · 图集引用 | A Rise UVS 7 file and two TEX 28 payloads were read back. Five reader-accepted negative cases failed semantic checks. A Wilds UVS 8 sample exercised shared layout fields only. | Full Wilds effect texture chain, actual atlas playback, authoring-tool compatibility outside tested fields |
| Lua cues · 动作特效 | The same 256 synthetic traces were replayed on Lua 5.4 and 5.5. Ordered commands, contact deduplication and world-space placement matched an independent calculation. | Live REFramework signals and callback order, actual emitter lifetime, glow, overlays, visibility and performance |
| NPC scope · 衣装与剧情 | A decoded costume exercise isolated two targets among five roots. A visibility simulation restored only live, previously owned renderers. | Real prefab rewriting, NPC scene selection, live fur, shadows and animation controllers |
| Mount attachment · 坐骑装配 | Reopened two original Blender rigs in five poses. Correcting the saddle parent removed motion drift while all 34 objects on the protected instance retained their transforms. | Actual Palamute or Seikret sockets, gameplay, collision, IK, motion range and cloth |
| Sound replacement · 音效替换 | A synthetic indexed PCM container preserved every byte outside one selected slot. Four simulated playback windows covered normal play, longer play, cancellation and speed change. | Wwise encoding, game bank loading, native event selection, fades and listening on the target build |
| Mix recovery · 音量恢复 | An in-memory Wilds exercise covered overlap, stale notifications, manual adjustments, mute and a change of session. | Device APIs, concurrency, write and readback failures, abrupt process exit and perceived balance |

**Clothing field observation · 服装实测** In Rise, an updated skirt appeared narrower in game. Light patches still appeared during a run. The [offline comparisons](../skills/mhrise-modding/references/layered-clothing.md) had sampled selected leg and garment pairs. They did not identify the visible surface or establish live cloth behavior.

崛起实机中，返修后裙摆收窄，但跑动仍有浅色块。离线检查只覆盖部分下身与裙装配对，未能确认露出的是哪一层，也未验证实时物理。

**Evidence terms.** *Offline* labels a file, scene, simulated operation or measurement. *In-game* applies to a named observation in a running game. A log alone confirms only the recorded event. *Failure* describes a reproduced symptom. *Hypothesis* is an explanation awaiting a discriminating test.

**证据口径。** 离线通过限于实际检查的文件、场景或测量。实机通过限于明确观察到的行为。日志只证明所记录的事件。已知失败与推测原因分别记录。

## Scope of this preview · 当前范围

The guides cover cosmetic assets, visual and sound cues, and offline diagnosis. Runtime advice combines historical observations and controlled tests. Live integration remains target-specific. The skills do not ship a model converter or audio encoder. Check local tools and permissions before converting any input.

当前涵盖外观制作、视觉特效、声音提示与离线诊断。运行时建议结合特定历史工程的观察和离线试验，实际接入仍需按目标验证。技能不附带模型转换器或音频编码器，Agent 需要先检查本地工具与素材权限。
