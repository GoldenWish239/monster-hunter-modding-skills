# Rise materials, texture binding and seams

Use this for an invisible piece, a dark facial seam, wrong gloss, hair shadows or a load failure after a material edit. Start from a working target in the same game and patch. In sampled Rise assets, material definitions used `mdf2.23` and textures used `tex.28`. Verify both on the actual target.

## Trace every slot

1. From each visible mesh group record the material table index, name and intended part. Enumerate every material in the effective MDF, its shader template, flags, typed parameters, texture semantics and resource names. Include hidden variants and lower LODs.
2. Resolve each logical reference using the current build's platform root, path conventions and version suffix. Compare against staged files and known installed dependencies. Do not append extensions twice. Record unresolved references separately when the inventory is partial. Detect two packages that resolve to the same destination.
3. After a texture directory change, compare the complete old and new lists, including hair, trim and alternate materials that share a map. **Failure** a historical rename changed the body reference but left the hair binding on the previous directory and loading went black. Diagnose stale dependencies before repainting.
4. For a new asset, give custom textures their own namespace. Keep the intended shader and unmodified parameters for the first test. For a layout change, use a writer that rebuilds offsets, string references, parameter values and texture tables together. Read the emitted bytes back.

## Match channels to the material

**Offline file probe.** A two-material MDF sample used internal header version 1 and 80-byte material records for extension 23. A Wilds sample also reported 1 but had different record sizes. Check the actual file revision and table offsets. If a separate decoded report is supplied, match its source digest to the exact MDF bytes. An unknown digest means the binding audit is incomplete.

In a single-image RGBA8 TEX sample, each mip had a 16-byte descriptor with an absolute offset, row pitch and length. Verify file bounds and remove row padding before comparing pixels. The stored row pitch may exceed visible width times four. These checks assume that specific layout. Block compression requires block-aware dimensions. Compare the declared sampling format as well as the bytes. A linear mask relabeled as sRGB can carry identical pixels and still sample differently.

These are **Offline** examples from two inspected weapon materials. The parameter, shader, slot and decoded bytes must agree before you use either interpretation.

| Observed selection | R | G | B | A |
|---|---|---|---|---|
| `UseNRRT=0` with NRMR | normal X | normal Y | white in this sample | roughness |
| `UseNRRT=1` with NRRT | roughness | normal Y | translucency | normal X |

Keep packed numeric data in a non-color sampling path. Use distinct, known values per channel on a test tile and inspect decoded values at several mips. A normal-looking color image can still be a wrong roughness or normal map. Check normal orientation and tangent basis under a rotating light before interpreting a recess as a bump. Do not apply a Wilds NRRO decoder to these maps.

If contrasting patches appear through a costume, use a fixed pose and temporary opaque per-layer colors to separate shading, sorting and [layer intersections](layered-clothing.md) before changing the shader.

## Isolate the symptom

- **Dark seam only when zooming out.** Inspect UVs per face corner. Check both sides of the seam against the decoded mip chain. If the footprint crosses onto another island, pad the island or move only the affected loops inside the safe area. Rebuild the mip chain. Confirm near and far under the same lighting. Avoid a global UV offset.
- **Hair darkens the face.** Distinguish shadows cast onto skin, shading received by hair and transparency sorting. Temporarily vary one material in an isolated test. A cast-disable flag cannot establish whether the surface receives shadows. If an ear shares the slot, inspect the ear too.
- **Load fails after an MDF change.** Restore the previous matched set. Compare a mesh-only candidate and a material-only correction where dependencies permit. **In-game** a revised material file alone restored loading in one case. **Hypothesis** both the previous table layout and scene-shader dependencies were plausible causes. The test did not isolate an individual field.

A structural pass requires resolved required slots, valid ranges, intended texture dimensions, mip presence and no unplanned material edits. A Blender render or byte round trip cannot validate engine lighting, clipping or the manager's installed state.

When checking a ZIP, compare effective destinations across selected components after removing the component folder. Keep duplicate paths visible until conflicts have been reported. If installed, the core skill's Fluffy audit covers variants, hashes and rollback.
