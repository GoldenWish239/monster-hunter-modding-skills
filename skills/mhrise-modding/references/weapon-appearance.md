# Rise / Sunbreak Long Sword appearance pilot

Build one PC Long Sword replacement from a blade, sheath, and textures the user made or has permission to use. Prefer a simple target with dedicated blade and sheath meshes. Keep its prefabs, actions, sounds, effects, and gameplay data intact. Use a legally owned installation as the private reference and keep extracted game files out of distributed packages.

## Resolve the equipment and its dependencies

1. Record the in-game equipment name, whether it is layered, and the installed build. Use an equipment-to-model table or inspect the equipment data to find its model ID. Confirm any table match against the installed build's blade and sheath prefab records.
2. Resolve resources from the base archive and applicable patch archives using the game's precedence. Keep an untouched copy and record the winning archive, relative path, format version, and hash. Read the prefab's mesh and material bindings for each part, then resolve materials, textures, and any accessory, chain, or part-visibility dependencies. A file with the expected number in its name may be unused. Historical samples used `.pfb.17`, `.mesh.2109148288`, `.mdf2.23`, and `.tex.28`. Confirm the actual files and reader support.
3. Find reverse references to each path you would override. Check other equipment rows using the same model ID, other prefabs borrowing the meshes or materials, and other consumers such as preview or event prefabs when present. List known affected equipment and the coverage of the search. Unknown coverage leaves exclusivity unverified. If sharing conflicts with the requested scope, propose a dedicated alternative and confirm it before changing targets. Unique paths for new artwork avoid replacing stock textures used elsewhere.

## Prove the export path, then fit both parts

Pick Rise-capable extraction, Blender import/export, material, and texture tools. Check their versions, output directories, and write behavior. In a new work directory, import and export each stock mesh with no edits, then reread the result. For an MDF edit, also read, write, and independently reread an untouched MDF. Compare semantics even when byte offsets differ. If an essential reader or writer is missing, record what it must support and stop before packaging.

In Blender, keep the reference blade and sheath together in weapon coordinates. Match the grip center, guard, blade axis and roll, then check the tip and sheath mouth. Compare front, side, and cross-sections along the blade. Overlay both parts in the sheathed pose and check for exposed edges and clearance at the opening. Preserve attachment origins and apply transforms to the custom geometry consistently before binding. Check winding and normals after any mirror.

Verify each actual visibility state before treating an overlap as a fit problem. If the blade is visible inside a hollow sheath, compare the blade surface and inner wall along the same rays at several sections in every relevant LOD. Inspect any missing wall hits. With a lower-detail-only failure, isolate that level before changing a shared pivot. Keep the original exterior and check the reopened geometry again.

Keep the target armature, bone order, bind matrices, material slots, and group/submesh structure for the first build. Select corresponding target surfaces and inspect their weights before assigning rigid or blended groups to replacement geometry. Reproduce the target's draw/sheath behavior, including any visibility groups. Some blades reuse one mesh with state-dependent bone scaling. Use the actual target weights and pose behavior to decide what to copy.

## Locate a grip error

**Diagnostic options.** These comparisons also work on other handheld props after identifying their own grip frames, movable groups and visibility states. The blade and sheath example does not imply that every weapon needs both parts.

1. Reproduce the reported pose with the original pair. Substitute only the weapon, only the outfit, then both if possible. Inspect each hand separately during draw, held contact and recovery. Some releases are intentional. A single projected gap may disappear in a side view.
2. Mark the palm contact, intended feature on the grip, shaft centerline and guard. Resolve error along and across the axis in weapon space. Compare cross-sections under each hand, excluding decorations from the shaft fit but checking their actual clearance. **Offline observation.** An apparently misplaced hand coincided with an oversized, off-center decorative handle. Moving the entire weapon would also have moved an already aligned component.
3. If both contacts shift together, test the visual assembly's offset with its dependent parts. For a local error try recentering the contact surface, changing its radius or sliding a guard while locking agreed endpoints. If only the new outfit fails, inspect finger and wrist weights or pose corrections. Disable competing offsets for the comparison. Choose the smallest reversible edit supported by the result.
4. Recheck untouched groups, weapon sockets, effects, stowed state and any mechanical travel. Preserve gameplay and action data. Use the same pose and user-marked landmarks to estimate residual error after each trial. Keep the original assembly if a local improvement breaks another state.

## Read back the exported files

Keep the target shader, flags, parameters, and binding layout. Inspect each texture slot and its UV and channel requirements. In one sampled material, `UseNRRT=0` meant NRMR with normal XY in RG and roughness in A. Verify the target layout before packing originals. Use a version-aware MDF writer for path changes and confirm every texture resolves to the staged file or the same-build game resource.

Build a small validator on parsed output records and the approved file list. Report the resource, failed check, expected value, and actual value. Treat unavailable checks as unverified and exit nonzero for failed required checks.

- Check headers and versions, buffer ranges, vertex/index bounds, finite bounds and transforms, UV layers, normalized finite weights, and valid bone references. Compare hierarchy and full bind matrices to the baseline, including scale.
- In one offline static test, extension 2109148288 carried internal version 21091000. Read both independently. Split vertices can change totals. Compare oriented triangles and their corner attributes per material before concluding that geometry changed.
- Compare LOD/group/submesh IDs and material slot bindings to the plan. Check shadow LOD references by where their entries point after export. Map each shared shadow record to its main LOD index in order, then compare those sequences. A link to the wrong main level can pass a membership test. Preserve intentional independent records if the original has them. Verify record identity separately from vertex-buffer sharing.
- Compare the normalized stage path set and per-file SHA-256 against the manifest. Flag case-insensitive duplicates, unresolved dependencies, and unexpected files. Exercise these checks with a missing texture and a duplicate path in scratch manifests.

## Stage, test, and recover

Stage a new Fluffy test directory with only the required runtime overrides under `natives`. Keep source files, manifests, and previous packages outside it. With the game closed, have the user uninstall overlapping versions, refresh Fluffy, install the candidate, and restart. Verify applied paths and hashes against staging and check Fluffy's installation records. Test save load, equip preview, idle sheathing, repeated draws and sheaths, attacks, distant LODs and cast shadows, then a comparable stock Long Sword. On failure record the first failing scene or action and restore the last playable package through Fluffy. Verify restoration in game. Isolate one file at a time where dependencies permit, or one self-contained change at a time.

- **Offline** — A historical borrowed blade and sheath pair resolved through another model's mesh records.
- **Failure** — A build with redirected prefabs for that pair produced a black screen on load. A separate historical build crashed after an MDF change that combined table and shader changes.
- **In-game** — A dedicated-target replacement loaded with stock prefabs. In another test, a mesh-only revision with repaired LOD references reached training.
- **Hypothesis** — Altered shadow LOD sharing was a candidate cause of a load crash. The MDF case did not isolate a single field. These observations apply to the tested builds and targets. Record each new result separately.
