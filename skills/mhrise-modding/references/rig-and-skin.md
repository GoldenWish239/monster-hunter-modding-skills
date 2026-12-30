# Rise and Sunbreak binding, pose conversion and distortion

Applies to cosmetic meshes with a known Rise target. A static accessory may need only the target's existing rigid joints. A full outfit, a companion and a weapon have different skeleton contracts. Determine which component actually supplies the hierarchy and which optional runtime extension is active.

## Capture the target before importing a character

Record the active slot, sex or body variant, meshes for visible and hidden pieces, skeleton, deform palette, joint constraints and chain roots. Identify accessories driven by helper joints. Keep any custom bone configuration paired with its exact target. Avoid replacing the base rig while stale custom data is active.

Use a duplicate of the unclipped source with original morphs preserved. Compare source and target landmarks at the hips, feet, hands and neck. Agree on scale and forward/up axes before adjusting limb rotations. Keep separate versions before posing, after baking, after binding and after export. That sequence lets you find the first damaged mesh.

## Pose and map

1. Enumerate the joints actually influencing each region. With MMD sources, look for parallel leg chains, toe extensions, shoe ornaments, IK controls and deform-only copies. Test a small control rotation. If shoes remain behind, identify which chain drives the shoe vertices before baking.
2. On a duplicate, transfer only the affected weights to the chain that will move in the chosen pose, or evaluate the original constraints correctly. Inspect the shoe tip and ankle at the baked stage. Later renaming cannot undo geometry that was baked in the wrong place.
3. Map by intended motion. For small rigid details use the matching limb or attachment. For cloth and accessories make a list of joints that must remain independently weighted. Compare per-bone vertex counts and total influence before and after mapping. Missing motion with a normal silhouette often indicates that fallback merged the accessory into a parent.
4. For a changed topology, restrict the donor search by side, region and surface, project onto a compatible triangle and interpolate its named weights. Normalize after combining mapped names. Preserve intentional seams while testing split copies of the same physical vertex. If installed, use the core skill's binding guide for an explicit matrix and rounding procedure.
5. Check the actual export profile. **Offline** a Rise character pipeline retained four influences per vertex. Verify the current target's encoding and writer settings before pruning. Track discarded weight and vertices that lose their only valid driver. A writer may use indices into a deform palette rather than raw skeleton indices.

## Diagnose an invisible or stretched part

**Offline format probe.** A synthetic skinned mesh with extension 2109148288 used 16-byte skin records with eight one-byte index slots followed by eight weight bytes. In that sample a positive slot's index selected a palette entry, which selected the skeleton bone. Resolve that chain before comparing weights by name. The slot capacity does not establish a recommended influence count for a real target. Inspect the declared vertex elements and stride first.

Swapping the first and last entries of a three-joint palette kept the file readable and every weight row at 255. All 36 stored rows then differed by named joint, and a bent pose exposed the problem. A readback importer also marked an unweighted anchor as deformable. Check actual palette membership and positive weights separately from the Blender flag.

- Confirm actual installed paths and active slot. Compare bounds, positions, visibility, required vertex channels and material flags. Check the complete local, accumulated and inverse-bind matrices for every bone against the matching donor. Verify parent indices, scale and orientation even when translations match.
- **Failure** in one companion head export, points were in the intended units while the bone basis contained a hundredfold scale and an axis rotation. **In-game** the part became visible after restoring the corresponding reference bone data on a rig with matched names and order. Do not apply a blanket inverse scale to other meshes. First establish whether conversion affected vertices, bones or both.
- For an ornament that lifts only in motion, test the nearby helper joint independently. A platform-specific runtime helper can rotate separately from the limb that occupies the same rest position.
- If adding a weapon changes an outfit, restore one weapon component at a time against the unchanged outfit. A chain filename in a log does not identify the mesh, bone table or chain as the cause.

For a garment, preserve region membership through any mesh join. Check [layer separation](layered-clothing.md) at rest, under isolated poses and after export. A body-only test can miss one cloth layer crossing another.

## Acceptance and rollback

Reopen the generated files. Check hierarchy and inverse relationships, active deform mapping, normalized weights, morph prerequisites and attachment names in each affected LOD. Pose the base and tip independently, both directions. Test protected regions for unintended displacement. Keep the previous mesh and matching runtime data until the user has checked loading, idle, running, crouching and the relevant draw or equipment change. Preserve the failing diff and restore the known-good combination if loading or motion regresses.
