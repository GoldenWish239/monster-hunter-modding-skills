# Transfer a skin without changing the intended motion

Use this for an authorized source mesh and a target rig, or to debug a mesh that looks right only at rest. Start with the smallest region that reproduces the problem. Keep a copy of the unposed source, including shape keys, helper bones, modifiers and the initial bind.

## Separate the spaces

Record units, axis mapping, handedness, rest pose, object matrices, armature modifiers, parents and any constraints. Distinguish the artist's object placement from a joint's rest transform. Two rigs may sit side by side for inspection. Compare them in their respective armature spaces or through corresponding anchors. Never transfer weights across the display offset.

Check data ownership before entering Edit Mode. In Blender two different objects can share the same armature or mesh data. Compare the data objects and their user counts, then make only the working data single-user if needed. Confirm the modifier still points at the intended rig. Record the reference's transforms, topology and named weights before editing and compare them after reopening.

For column vectors with homogeneous points, a mesh vertex in rig coordinates is `inverse(rig_world) × mesh_world × point`. Map the two rig frames using matching rest landmarks if they differ. For a skeleton with parent-relative rest matrices `L`, accumulate `B_child = B_parent × L_child`. Compare full matrices after converting both sources to one convention. For row vectors reverse multiplication order. Identify whether the format stores an inverse global bind or a mesh-relative inverse before testing any identity.

- In Blender, a bone's `matrix_local` is in armature space. Compute its parent-relative matrix using the inverse of its parent's rest matrix. Head and tail alone cannot detect a roll error.
- Compare names, order, parents, deform membership, handedness and scale separately. Include all sixteen elements. Check finite values and nonsingular transforms. Where an inverse global bind is defined in the same space, its product with the global rest transform should approximate identity.
- An object offset, a wrong joint basis and incorrect skin assignments need different fixes. If a replacement must retain the target rig, restore from the matching approved target only after validating identity and hierarchy. Do not overwrite an unrelated skeleton or reinterpret numeric indices by position.

## Prevent damage during pose conversion

Before baking a T-pose, inspect which joints actually move the weighted vertices. MMD control, IK, duplicate limb and accessory chains may overlap at rest. Rotate one control at a time on a duplicate. Check toes, shoes, wrist details and garment edges before committing the pose. Preserve morph correspondence. If a descriptor needs baking, keep the original and transform corresponding morph deltas consistently. A mesh torn by an earlier bake needs rebuilding from the intact stage.

## Transfer by region, then by distance

1. Establish a bone-name mapping and an allowed set per part from a matching donor. Record unmatched or many-to-one entries. Silently merging an unmapped accessory into its parent can leave a valid normalized skin with no motion.
2. Match the donor surface by role, side, material, connected component and intended articulation. Check the chosen boundary visually. Close parallel sheets, sleeves beside a torso and opposing fingers can be closer to the wrong surface than the right one.
3. For different topology build a triangle search per compatible region in the common rest space. Project each new vertex onto the nearest compatible triangle. Reject implausible distance, side or normal mismatches. Use barycentric weights to interpolate each donor bone's contribution. Report unresolved vertices instead of assigning a convenient parent. Use a rigid assignment only when the target is rigid.
4. Merge contributions that map to the same joint. Reject nonfinite or negative weights. Report zero-sum vertices. Apply the verified target's influence limit and record how much weight was discarded before normalization. Exclude utility groups that do not drive the armature.
5. For an integer encoding with verified total `Q`, one deterministic option is to floor each normalized weight times `Q`, then assign the residual units to the largest fractional remainders, using a stable tie break. Compare by bone identity after remapping. Check that small intended influences survived. A valid total alone cannot identify the correct bones.

## Pose and read back

Record the rest coordinates and the expected moving and stationary regions. Test a positive and negative local rotation at one joint at a time, then a combined pose. Re-evaluate modifiers after every change. Compare deflections in a common frame, including points expected to stay still. A normal-looking rest pose is a weak test because the rest skinning transform cancels.

For linear blend skinning in one rig space, a useful reference is the weighted sum of `posed_global[j] × inverse(rest_global[j]) × rest_point`. This check assumes linear blending, matching spaces and no additional deformers. Use the actual evaluated stack for other cases. Do not compare different topology by vertex index. Compare matching landmarks or displacement predicted for the new points.

Reopen the **saved** result in a fresh process. Inspect the exported bone remap, quantized influences, full transforms, seams and poses again where supported. Split vertices at UV boundaries may duplicate a position. Keep distinct physical layers separate. Include one bad sample such as swapped left/right weights with a sum of one. Require the validator to reject it. Preserve a rollback copy and describe remaining animation, physics and game checks separately.

For adjacent sheets, record which pairs should move together, slide, touch at a seam or stay apart. Include a rest-shape control and test each relevant pair on the evaluated surface. A clean body-to-garment test says nothing about two garment layers. Check an intentional contact and a deliberately displaced patch before trusting a large pose sweep.

## Run an independent Blender check

For a repeatable batch test, write two small local scripts or two modes of one script. The first reads the original, checks ownership and writes a new file. The second opens the saved candidate as the active file, reads a protected reference snapshot and evaluates poses without saving. These example filenames are for scripts you create in the user's scratch project.

```sh
blender --background --factory-startup --disable-autoexec input.blend --python-exit-code 1 --python build.py
blender --background --factory-startup --disable-autoexec candidate.blend --python-exit-code 1 --python verify.py
```

Use trusted scripts and explicitly load any required add-on in that process. Document any disabled drivers that limit the test. Raise an error on a failed invariant. After applying each pose update the view layer, inspect the evaluated mesh through the dependency graph, and restore the rest state between trials.

**Offline** in one original two-strap test, the geometry looked intact at rest. One strip had valid sums assigned to its neighbor's joint. Two points on the other strip had no deform weights. Matching the donor by material region before projection fixed the cross-talk. Matching the complete rest matrix also caught a roll discrepancy despite identical heads and tails. The check compared the original and repaired files in seven poses including two combined rotations.
