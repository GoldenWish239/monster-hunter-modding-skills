# Wilds · provider scope and emitter lifetime

Use for native action effects, missing petals, shared trails or effects that appear on unrelated equipment. Keep a clean build, authoring copy and the intended active component list. Only inspect files the user may use. For conditional effects see [action checks](action-effects.md).

## Reconstruct the route

1. Identify the actual action and its nearby negative controls such as a mounted finisher, alternate combo or unsheathe. With a build-matched viewer, correlate the motion, its VFX range track and provider request. A collision request set may help identify the move. Keep attack, damage, collision, cancel and sound data untouched. Compare effective revisions per resource. The latest patch may leave an older track active.
2. Trace the equipment usage references, action provider, weapon prefab provider and any shell or projectile provider separately. List provider namespace, request or element ID, target EFX and group. Record timing, attachment, flags and other consumers. Distinguish a resource inventory from the serialized references actually used. Fail closed on an unavailable target schema or unresolved route.
3. **Offline observation.** In a long sword profile the unsuffixed action provider contained action resources and a shared trail, while the similarly named weapon provider contained a different set of weapon and ground effects. An equipment search returned dozens of links to the second file. It did not identify the action entrance. One action request was shared by a special draw slash and a mounted finisher at different track frames. Test both.
4. Build reverse references for each file, provider entry, group and texture. A path containing a weapon code can still be shared across classes. A copied EFX referenced by a shared provider still affects all consumers of that entry. For exclusivity prove an independent branch or a scoped runtime route. Record unresolved stock references as unknown until verified. Do not fabricate a missing file because a name looks like a dummy.
5. On a staged copy change a single distinguishable visual feature and inspect the full decoded difference. Restore on unexpected scope changes. Compare neutral, target and unrelated actions before adding a second effect.

## Match this build's format family

One observed profile used PFB 18, EFX 5571972, UVS 8 and TEX 241106027. Suffixes identify candidates. Confirm headers, optional sections and actual dependencies. Check a version-specific reader such as [REE-Lib](https://github.com/kagenocookie/RE-Engine-Lib) against a no-edit sample before allowing it to write. Supply matching local type data where required. Inspect unknown records and reference counts. If a tool discards fields, preserve that layer and audit manifests only.

- **PFB.** Resolve the resource list and the serialized object graph with matching type definitions. Check object ownership, table counts, array lengths, request-to-group mapping and encoded path destinations. For same-width path substitutions count encoded bytes, terminator, every intended reference and every unrelated occurrence. Rebuild with a supported serializer for changed sizes. Reopen and compare the resulting graph. Abandon edits that only happen to leave readable strings.
- **EFX.** Compare group index, parent and child emitters, enabled state, delay, lifetime, attachment, facing, blend mode, bounds and referenced dependencies. Probe one group, then one child. Keep template-specific fields together. Avoid applying Rise header constants or mixing a flag set from another emitter type.
- **UVS and TEX.** For a single sprite and a short sequence, check atlas frame rectangles, cutout counts, winding, UVs within each cell, sequence indices, alpha and color interpretation. A local v8 example stored a terminated UTF-16LE texture reference followed by alignment padding to an eight-byte boundary. Do not force a Rise fixed-width tail onto it. Verify actual cell order by marking the first and last frames of an original atlas. Check the exported texture and any stream counterpart.
- **Deployment.** Inspect the enabled file union and hashes. Two optional packages redirecting the same provider cannot be assumed to compose. Preserve an explicit route back to the unmodified provider and every paired file.

**Offline EFX control.** A synthetic 5571972 group with two entries retained a PlayEfx reference to a child in the same revision. Independent byte inspection found PlayEfx type 139 and Life type 94. Each of the three tested attributes included a four-byte size field missing from its Sunbreak counterpart. Confirm the selected revision and field lengths before advancing through a record.

Inspect every referenced file, including nested effects. Validate group members against entry counts and check the intended Appear, Keep, Vanish and KeepHold ranges. The library rejected an invalid group member but could open a sample containing both a dangling child path and a reversed Appear range. File parsing did not validate either condition.

**Offline UVS control.** A reader accepted identical synthetic UVS bytes under both the v7 and v8 profiles. The v8 case still lacked a matching Wilds texture. Treat this as evidence of overlapping parser layouts only. Resolve the texture revision and every sequence reference from the actual build.

## When a directional sprite turns unexpectedly

**In-game failure.** An asymmetric motif pointed in inconsistent directions. The proposed axis and UV changes were checked offline only. Establish the intended direction first, such as along travel, outward from a socket or upright on screen.

Mark the top of a scratch texture and inspect the sampled atlas cell, UV order and any mirroring. Hold that mapping fixed while rotating the emitter under a fixed camera, then orbit a stationary emitter. Try motion along a known axis and against it. Record which axis reverses, which tracks the camera and when foreshortening hides the shape. Check near-zero speed and travel toward the camera. A single pre-rotation may compensate for only one view. Test a UV correction and a basis correction separately before combining them.

When changing an attachment or provider, compare the original cue immediately before and after the custom one in the same motion. Record socket, position and timing, then interrupt and repeat. A neighboring stock cue moving with the edit is a reason to restore the original route and isolate the shared consumer. Confirm sharing on the target build.

## If only part of an effect appears

**In-game observation.** A short ring cue showed a partial arrangement despite group-selection logs. **Offline observation.** Only a small fraction of the emitters were scheduled immediately. The rest started several updates into the effect. **Hypothesis.** A short-lived request or parent could end before its children started. Neither the trace nor the count proves that mechanism.

For a minimal experiment use one immediate marker and one delayed marker in the same group. Hold texture, transform, size, parent, bounds and camera constant. Then change only start delay. If appropriate, start children together and put staggered motion within the live sprite or emitter animation. Compare peak overdraw, particle lifetime and repeated activations. In one trial the immediate-start revision looked better in game. The number of visible children was not measured.

For a stuck load, stop at the last stable set. Reintroduce exactly one provider, EFX group or atlas dependency family at a time, with its matching references intact. Do not reinstall a known failing bundle merely to confirm the symptom. Confirm later actions and equipment swaps separately.
