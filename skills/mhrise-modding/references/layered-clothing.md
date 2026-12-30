# Rise / Sunbreak · layered clothing and clipping

Use this during the first fitting as well as after a report of flashing patches, a widened silhouette or exposed skin. It applies to overlapping panels, lining, cuffs and trim. Skip pairs that do not exist. Choose a test that could distinguish the likely causes on this garment.

## Find the first change

Keep the authorized source, a last playable set if available and a disposable copy. Before joining meshes or packing an atlas, retain a face map of body, undergarment, lining, outer panels, reverse faces and decoration. Material names are clues. Check connected regions, winding, UVs and where each surface should be visible. If the map has already been lost, recover a small suspect patch from the source or mark the attribution uncertain.

Compare aligned front, side and back views at the same scale and pose. Mark the closure, waist, hips, knee line and hem where relevant. Measure local width, depth and gaps in garment space. A wide design may be intentional. Ask which silhouette to preserve if the references disagree.

- **Already wide in neutral.** Compare source, pose conversion, fitted mesh and reopened export in order. Check applied scale, bind pose and any offsets baked into the vertices. Preserve the approved contour while testing motion.
- **Changes under animation alone.** Pose waist, helpers and limbs separately. Track each affected strip from attachment to free edge. Compare the first divergence with [skin and bind data](rig-and-skin.md).
- **Changes after settling or stopping.** Where supported, compare equivalent poses with secondary motion off and on. Check [anchors and Chain](chain.md), collision participation and competing controllers. If no equivalent control is possible, keep the solver explanation open.
- **Changes mainly with view or distance.** Hold the pose. Rotate the camera, compare LODs and inspect [materials](materials.md), culling, transparency and depth conflicts. Geometry can also become visible from only one angle.

## Identify what crosses what

Use contrasting opaque diagnostic colors in a scratch view. Hide one region at a time, then restore the real materials. Check a section through the suspect point. A pale patch alone cannot identify the surface. A single sheet drawn on both sides has no second shell to delete.

| Candidate | Discriminating observation | Reversible experiment |
|---|---|---|
| Body against clothing | Knee leads the failure on one stride. The lining may hide the leg. | Inspect body against inner and outer surfaces separately. Vary hip flexion and knee bend independently. Test local clearance or same-side follow while holding the opposite panel fixed. |
| Blouse or waistband | A side or back patch is present before a step. | Inspect the closure and concealed upper edges while bending and twisting. Test a local fit or shared attachment band without moving the hem. |
| Coincident reverse faces | Same triangle positions in opposite winding, possibly with split indices. | Compare unordered position triples at a recorded tolerance, then winding, UVs, weights and intended inside views. Hide only the confirmed redundant patch. Check the underside, seams, shadows and decorative border before considering removal. |
| Separate lining | A gap at rest closes or inverts when bent. Matching seam points alone prove little. | Pair corresponding landmarks or project onto the matching panel only. Compare the signed separation along a consistent local outward direction. Test local spacing or compatible motion at the seam. Retain intentional independent motion farther away. |
| Fold or trim | A panel crosses itself or a border peels away while both body tests pass. | Check non-neighbor triangles within the panel and trim against its supporting edge. Bend one joint and follow both edge traces. Preserve intended folds and exposed lace. |

For curved layers, constrain projection by region, side and height. A nearest point across a fold can select the opposite panel. For a hit on a corresponding triangle, interpolate its influences with barycentric weights as a trial only where the layers should travel together. Compare the exported, pruned and quantized influences again. Keep the original when the trial collapses a pleat or suppresses desired motion.

## Make a failure measurable

1. Reopen the candidate. Evaluate deformed triangles for each relevant pose in one coordinate system. Sample both sides of a stride and transitions around the reported frame. Add start, turn, stop or crouch where the symptom warrants it. Record actual coverage and any unsupported drivers.
2. For each surface pair, collect overlap candidates with a triangle hierarchy or sectional checks. For a self-test exclude the triangle itself and inspect shared-edge contacts separately. Verify crossings with local sections, gap order and matched views. Log pose, pair, face IDs, location, visibility and allowed seam contact. A fully displaced patch can already lie outside another shell with no intersecting edges.
3. Check the checker. On a copy, move a small lining patch through the outer surface while the leg stays clear. The layer test should flag the change. Keep a valid touching seam and intentionally exposed trim as controls. If both copies pass, inspect selection masks and deformation evaluation before adding more poses.
4. Change one cause at a time. Compare against the same failing pose and a previously good one. Require the intended outline, motion and inside detail to survive. Recheck in game from the matching views and with the requested outfit. Restore the last matched mesh, material, Chain and any changed controller on regression.

## Reproduce the blind spot without game files

**Offline control, Blender 3.0.** Make three parallel strips representing body, lining and shell. Give each strip three rows of two vertices with matching projections and split the two quads into four triangles. Keep the body inside. Save and reopen. Use shape keys on the lining, update the dependency graph and compare evaluated triangles in a common space. Record both bounding volume hierarchy (BVH) overlap candidates and the sign of each vertex's offset from its corresponding shell point along the outward normal.

| Lining pose | BVH pairs with shell in this trial | Independent section check |
|---|---:|---|
| Inside | 0 | All gaps point inward |
| Middle row moved outside | 4 | Four triangles straddle the shell |
| Entire lining moved outside | 0 | All four triangles lie outside |
| First row touches at an allowed seam | 1 | Two contact points and no crossing |

The body tests stayed clear throughout. These counts depend on triangulation and contact tolerance. The sign test is exact for these matched planar projections. On an arbitrary garment, validate correspondence and local orientation before classifying a fold.

## What prior tests established

- **Offline.** Both mirrored running samples in one outfit returned zero leg-to-skirt candidates while a separate upper-garment-to-skirt test still returned candidates. Counts alone did not establish visible penetration.
- **Observed failure.** Pulling an inner panel inward still exposed a contrasting patch under flexion. Selective removal was tried on confirmed reverse geometry while retaining the border. The tester later accepted leg clearance on that revision. Several things changed, so the contribution of removal remains uncertain.
- **In-game observation.** A different revision looked narrower yet still flashed lighter patches in motion. Its offline gait sweep tested selected lower-body pairs and omitted cloth self-contact and live dynamics. The offending surface remained unidentified. Report untested pairs explicitly.
