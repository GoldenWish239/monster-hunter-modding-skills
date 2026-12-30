# Rise / Sunbreak · Chain, anchors and skin

Use for hair, hemlines, sleeve ends and ornaments. First identify the moving part, its equipment owner and the exact animation. Get the neutral model, exported MESH, corresponding Chain, a known working reference and the solver or script versions. If only a scene is available, diagnose the rig and pose it without claiming native physics.

For clothing, identify the surfaces first with [layered clothing checks](layered-clothing.md). If the reference is for motion alone, keep the user's outline and rest geometry as controls. Compare attachment, axes, weights and response separately. Bend one strip and check the neighbor stays independent. Reopen all affected LODs and compare the protected shape, UVs and shading. A successful motion reference may have a different cut or skeleton.

## Build a small working control

1. Record active outfit and slot, dependencies, conflicts and any joint controller. Resolve which prefab or equipment path actually loads the chain. Separate a script-driven accessory from native Chain. Two writers can hide a valid change. Keep original physics on unrelated parts.
2. **Offline profile.** A tested family uses MESH 2109148288 and Chain 48. Verify the build and file header. Check [RE Chain Editor](https://github.com/NSACloud/RE-Chain-Editor) support for this version and do a no-edit read/write/read on an authorized copy. Compare settings, groups, nodes, model collisions, links, wind and optional data. If the round trip drops data, use read-only inspection or another supported writer. Do not use a Wilds Chain2 layout.
3. Inventory bones, parent links, bind transforms and actual vertex support on each exported LOD. Pose one middle joint before tuning. If the ornament only follows the chest, compare the original vertex groups with the final deform palette. **Observed failure.** An unmapped accessory's weights had all been merged into its nearest mapped ancestor. Restore the source correspondence and joint placement, transfer only the affected region, then prune and normalize to the tested profile. Recheck quantized weights and deformation. See [rig checks](rig-and-skin.md).
4. Choose a nearby working chain with similar length, function and anchor movement. Preserve a fixed band at the seam. For a first short-chain trial use two distinct joints including a tip, even if the tip has no direct weights. A local sample set contained groups of two through seven nodes. This does not establish engine limits. Preserve helper joints required by existing constraints.
5. For each simple group check the terminal name **and** its stored hash against the intended MESH joint with a version-aware reader. Resolve N nodes including the terminal by walking N−1 parents, then one more for the anchor. Compare with the intended ordered path. Reject ambiguous names, a missing parent, cycles, zero-length steps, mismatched counts or settings IDs. Inspect any additional node constraint target separately. Do not infer the anchor from a similar joint name.
6. Verify where the reader places direction axes by projecting a matching donor's limit directions onto its bind segments. Compare parent and current bases on rotated joints. Record angle mode, quaternion order, reference axes and intentional offsets. Convert degrees to radians once for angleLimitRad. A limit specifies the permitted excursion about a direction. A tighter cone cannot repair the wrong rest axis.

## File-level control

The original editor is archived. A local Chain 48 reader and writer preserved a synthetic two-group file byte-for-byte. It used the version followed by the magic `chan`, a stored terminal name and hash, and separate setting and collision references. Check table bounds, record strides, counts and alignment before following pointers. A valid hash for a different branch, a wrong unit axis, a dangling settings ID and an unresolved second capsule bone all survived parsing. A fifth test changed just the external parent and left the file identical. Compare the resolved path, including the anchor, to a separately recorded design.

## Choose the change by the symptom

| Observation | Controlled test | Check before proceeding |
|---|---|---|
| Front panel lifts at rest | Pose the waist and animated helper separately. Hold weights fixed while comparing anchors. | Does the anchor already lift the seam with dynamics off? |
| Knees pass through only while running | Separate hip flexion and knee bend. Inspect left, middle and right front strips by height. | Compare same-side thigh influence with cross-leg mixing. Preserve the trim and surface together. |
| Rear panel rides up | Compare direct leg weight against a waist helper and a small hem contribution. | Check coverage at high step and when stopping. Measure front and rear separately. |
| Hair inverts or feels rigid | Pin the root band. Check axes, relax only the middle and tip, then vary damping separately. | Inspect head turns and returns. Do not retune every group sharing a setting. |
| Sleeve clips the wrist | Isolate forearm twist, elbow flexion and raised weapon. | Keep cuff and lining together. Avoid driving the same region twice. Treat this as a test proposal. |

**In-game, one skirt.** Putting every root on a moving helper raised the front. Moving every root back reduced lift but brought penetration back. Increasing thigh following everywhere over-lifted the rear. A mixed approach worked on that garment, with front and side following the legs, selected rear roots on helpers and little direct leg influence at the rear hem. Re-evaluate the pattern for the new cut. Copying its constants would skip the cause.

## Test one variable and retain the control

For capsule tests map both endpoint joints, local offsets, radii and filters to the actual skeleton. Check the node shape, radius and group participation. As an offline screen, project a point onto the finite segment, clamp to its endpoints and subtract the combined radii from the distance. Handle a zero-length capsule as a sphere. Test both sides and record unit scale. This proxy cannot establish solver response or full surface clearance.

Reopen the file. Compare the changed field set, shared setting users and node order. For a directional edit verify the reprojected axis. For a tuning edit preserve directions. Request short clips at idle, start, stop, turn, stride and crouch with the same outfit and camera. Record penetration, overshoot and settling separately. A capsule merely present in the file proves no improvement. Restore the last matched MESH, Chain and any changed controller on instability, loading failure or loss of motion.
