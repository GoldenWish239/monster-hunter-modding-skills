# Wilds weapon appearance pilot

Start with one authorized custom long sword and sheath or a simpler single-piece weapon. Keep the target's animation and physics. A blade-only request still requires measuring its relationship to the existing sheath.

## Find the actual target

1. Record the game build, equipped weapon, active layered appearance and variant. Match the displayed name to an equipment row, then confirm the weapon class, model ID and prefab reference. **Offline** on one data set, internal `LongSword` rows described great swords while `Tachi` described long swords. Cross-check against geometry and category before choosing.
2. Resolve the effective patch for each dependency. Compare regular and alternate entries, including any `First` variant. Follow prefab references to each model, material, texture and companion stream. Record the original relative paths and hashes. A paired weapon may have two different rigs. Identify blade and sheath by geometry and attachments.
3. Invert the mapping. List all upgrade stages, appearance aliases and other prefabs that resolve to each planned override. One model change may affect a whole upgrade line. If the requested scope is narrower, report the conflict and look for an independent approved target. Do not silently switch equipment.
4. Inventory chain, constraint, cloth, fur, storage and visibility dependencies. Fewer direct dependencies simplify a pilot. Indirect components and animated groups can still exist. Keep the original prefab and secondary systems intact for a static visual change.

## Test the writer on a copy

Use an importer and writer that agree on the target revision. In an isolated session import every LOD and visibility group, retaining the material table, vertex colors, skinning, UVs, custom normals, skeletons and transforms. Export with no intentional edits. Reopen the actual files in a fresh session and compare the parsed records. Preserve the relation between main and shadow LODs where present.

For each mesh and texture determine whether the export references external data or embeds it. For byte ranges relative to a file start, check that offset and length are nonnegative, offset is at most file size and length is at most file size minus offset. A span ending exactly at EOF is valid. Resolve units and the origin before applying this test. A matching filename alone cannot establish that an old stream fits a rebuilt main file. If the writer silently drops groups or the relationship cannot be established, stop that build and preserve the diagnostic. Never fill a gap by blindly packing an original stream.

## Fit and bind

- Place both reference parts in a common sheathed pose using their own rest transforms. From the grip center, blade direction and guard plane construct a frame for the custom model. Match roll using the cutting edge. Apply the alignment to the new geometry. Preserve the target pivots and bone matrices.
- Match the intended grip span and tip position. Check the throat, guard and pommel in side and end views. Preserve any intentional open channel. For a curved blade, sample sections perpendicular to its centerline.
- Inspect how the reference deforms through draw and storage. Assign rigid regions to the corresponding target joints. Transfer blended weights only across corresponding surfaces, keeping the two rigs distinct. Verify normalized weights after quantization. Compare complete bind transforms and parent indices in one coordinate system.
- Build each required group at every intended detail level. Keep transitions and silhouette consistent. Inspect index limits after vertex splitting at seams. **Offline** one paired export had eight levels and two visibility groups per part. Derive counts and index width from the current target.
- Start with compatible target material bindings. For new textures verify shading model, channel packing, tangent basis, masks, alpha mode, UV seams and lower mips. Inspect every material slot. Use distinct paths for original artwork and resolve each reference on the finished files.

## Make the offline check falsifiable

Write a small comparison tool for the parsed records. Key records by part, LOD, group and submesh. Detect duplicated keys before building a lookup. Compare expected and actual keys in both directions. Reject missing or extra records outside the approved change list, invalid indices, non-finite values, unbound vertices, material mismatches or incompatible streams. Include a failing test with a missing distant group. Give each error a part and level. Keep unavailable checks separate from passes.

In the closed pose, transform each part's triangles into the same frame. Use a spatial index for candidate intersections and confirm contacts with triangle tests. At sampled sections, cast rays toward both sheath walls and compare blade surface distance with inner wall distance. Report the smallest signed clearance, sample count and missing hits. Exclude intended openings explicitly. A positive sampled margin cannot prove the entire draw animation clears.

Repeat at each level. If only the distant lining intersects, compare equivalent physical sections before changing any shared transform. Protect vertices shared with the exterior. Reopen the saved correction and verify the grip, throat and untouched surfaces. Record ray directions because a slanted ray and a thickness-axis ray can report different negative gaps at the same defect.

**Offline** a synthetic static export using extension 241111606 carried internal version 240704828. Verify both against the installed target. Compare oriented triangle corners including UVs per material when seam splits change vertex totals. A static two-group test does not determine the file split or rig required by a real weapon.

## Stage and verify

Create a fresh Fluffy component whose content root exposes `natives/` and preserves the actual target paths. Include only required overrides permitted for that delivery. Keep manifests and authoring files outside it. Compare archive contents to staging by relative path and digest. Check case-insensitive collisions and dependencies separately. Keep a last usable package.

For an authorized user test, close the game, disable conflicting packages, refresh and install through the manager, verify the applied version and restart. Test equipment preview, near and far views, repeated draws, swapping to the secondary weapon, riding and dismounting. Include a shared upgrade and an unrelated control.

- **In-game** a paired long sword replacement was accepted for appearance on one model family. Mounted clearance and unrelated weapons require their own observations.
- **Failure** if a model reverts only at distance, record the transition and which part changes. **Hypothesis** a stale stream, missing LOD or alternate resource may be involved. Inspect those separately before changing weights.
- If loading fails, keep the log, disable the candidate, restore the last usable version through the manager and verify the baseline. Compare the smallest corrected set of mutually dependent files. Do not test a broken pair in isolation.
