# Wilds rig and skin checks

Use this when a replacement stretches, loses motion or moves a neighboring part. If the input is only a Blender scene, run the geometry and pose checks now and leave target-file claims open.

## Pick the correct reference

Map body type and equipment design separately. Check the effective patch, model, visible outfit and referenced prefab for each configuration. Two body types can use the same design through different resources. A hunter, an NPC, a companion and a mount can use different bones and scene instances. Choose the rig actually attached to the visible component.

Inventory the base skeleton, deform table, optional joints, Chain2, constraints, collision presets and cloth references. Preserve the known-good base transforms and hierarchy while isolating an added part. An invisible placeholder can still supply required joints. Removing an entire component to hide one surface can change how the rest is driven.

## Verify a replacement against a donor

- Compare both rigs in armature coordinates. In Blender, compare every bone's armature-space rest matrix, its relationship to the parent and its inverse, allowing only deliberate differences. Check joint roll even when heads, tails and names match. Keep object placement separate.
- Map the replacement to corresponding donor surfaces by side and function before projecting. For neighboring layers, use separate material or connected-component searches. Interpolate the donor triangle's weights at the projected point. Do not copy by vertex index across different tessellations.
- Inventory vertices without positive deform weights, invalid sums and assignments outside each region's intended driver set. Restore the missing influence from an approved matching region. Preserve the artist's surface and material boundaries. Check every LOD separately.
- When available, use the core skill's binding procedure for projection and quantization details. **Offline** one Wilds export used up to six influences with a byte-weight total of 255. Confirm actual writer settings, packed indices and decoded values. Never infer a global rig limit from this example.

## Feet sink or float

**In-game failure.** A replacement NPC's shoes sank into the ground. An offline edit moved the lower surface and tested several rigid tilts. That trial omitted locomotion, terrain and inverse kinematics (IK). The fix remained unconfirmed.

For a hunter or NPC, compare the stock and replacement actor in the same outfit state, camera and place. On flat ground check heel and forefoot separately, then step, stop and try a slope. Distinguish the planted foot from the swinging one. A constant local offset suggests checking sole thickness, scale and bind landmarks first. A bend-dependent error calls for posing the foot and instep independently and reading back their influences. A terrain-only error calls for a matched runtime comparison of the original gait and IK. Check a low side view before raising the whole actor. Undo a trial that improves idle but causes sliding or floating during motion.

## Isolate the failure

**Offline format probe.** In a synthetic skinned mesh with extension 241111606, the first half of a 16-byte skin record had two little-endian 32-bit words. Each held three 10-bit palette indices at shifts 0, 10 and 20. Treat the top two bits separately. The second half held byte weights, with the last two bytes zero in this sample. Confirm the vertex descriptor and supported layout before decoding another build. Reading eight single-byte indices as in a tested Rise layout will misidentify joints.

Map positive slots through the palette to bone names. A deliberate swap of two palette entries preserved rest positions, matrices and weight totals in a four-bone test. All 36 stored rows then mapped incorrectly and a bent pose diverged. Test both the intended drivers and the regions that should remain still. The importer's deform checkbox alone is insufficient.

| Observation | Minimal experiment |
|---|---|
| Whole body stretches at rest | Compare target selection, base matrices, parent order, deform remap and prefab drivers against the last good version. Start with geometry on the unchanged target setup. |
| One ribbon drives its neighbor | Keep the base still and rotate one anchor in both directions. Count moved vertices on each layer and compare group names. Repeat with the other anchor. |
| Base walk looks normal but ends flip | Assess the same pose with secondary motion isolated. Check the first rest segment against the limit direction in the reference chain's coordinate frame. Do not tune stiffness until orientation is established. |
| Only one body type or preview fails | Compare the actual paths and active rig instance for that scene. Verify the other configuration separately. |

**Failure** in a hunter case, undoing a manual bone reorder did not resolve full-body stretching. **In-game** locomotion returned after changing both the base rig and prefab setup. **Hypothesis** the interaction between these components mattered. That comparison cannot identify a single faulty field.

Save a new version. Reopen it, compare protected vertex positions, material assignments, parents and bind data, then repeat the independent poses. Report which components moved and how far. A Blender pose test cannot establish in-engine animation blending, Chain2 simulation or cutscene behavior. Revert the altered rig and its matched dependencies together on regression.
