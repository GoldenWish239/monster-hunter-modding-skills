# Wilds material and texture diagnosis

Check a same-build reference for each model variant. **Offline** Wilds samples included `mdf2.45` and `tex.241106027`. Check the internal format and required streams separately. A valid file suffix alone tells you little about how a shader uses it.

## Inventory before changing a color

- Join each mesh slot to its MDF material, shader template, flags, parameters, texture role and actual logical resource path. Record the body design, dye state, LOD, alternate model and lighting or shader mods affecting the scene. Preserve working assignments on unrelated parts.
- Inventory texture size, compression, mip levels, color-space treatment and external companion data. For a byte range relative to the beginning of a file, require nonnegative offset and length, and length no greater than size minus offset. Keep the original layout until a writer demonstrates it can produce a coherent replacement.
- Resolve the texture through the effective patch and the planned staged destinations. A different filename for each variant is not guaranteed. List other materials and items sharing the resource. Test any required remap on every slot, including supporting or rarely visible pieces.

## Distinguish packed maps, masks and color

**Offline file probe.** One two-material MDF with extension 45 reported internal header version 1 and 100-byte material records. Recheck shader LOD, extra flags, bake array fields and auxiliary index lists after writing. The internal header number alone did not distinguish this layout from a tested Rise MDF.

In a single-image RGBA8 TEX with extension 241106027, a 16-byte descriptor per mip described the unpacked image. An additional 8-byte entry per mip gave stored size and offset relative to the payload. The largest level used GDeflate while smaller levels were raw. Validate stored ranges using the storage table, then compare decoded pixels after removing padding. A compressed mip's byte count need not equal the unpacked row pitch times height. Confirm layout and compression per level before applying the same interpretation elsewhere.

**Offline** one Wilds preview pipeline for `NormalRoughnessOcclusionMap` took roughness from red, ambient occlusion from blue and the encoded normal from green and alpha. The normal pair needs the target decoder. Do not treat it as a generic RGB normal, swap the pair using a Rise recipe or decode it twice. Probe each channel independently in a duplicate material. Keep scalar data out of unintended sRGB conversion.

An alpha channel can control opacity, a material mask or another parameter. Follow the actual shader and selected flags. Check which UV set supplies each sample. In a tested preview, AO could be sampled separately from the normal and roughness path. Test by moving one UV layer in a disposable copy and observing exactly which effects move. Keep the final UVs unchanged unless the experiment establishes a mapping problem.

Use separate tests for albedo, dye masks, emission and scene lighting. Lock camera, exposure, time and active equipment. Compare a stock reference at the same position. A global brightness setting affects the entire frame. Do not bake a compensation into shared textures until a material-local cause is established.

## When a cloth or feather surface goes black

1. Compare the same piece from both sides. Mark front and back faces using the evaluated mesh with final transforms. Inspect negative determinants after mirroring, triangle winding, custom normals and tangent handedness. Disable an added outline shell only in the test copy to check occlusion.
2. Compare the affected material against nearby unaffected metal or trim, then isolate dye and mask changes. If only selected panels face inward, correct those faces and inspect shading discontinuities. Avoid globally reversing deliberately inverted outline shells.
3. Verify the correction in every LOD, including edges and alpha-cutout cards. Compare all protected triangles, weights, UVs and materials by semantic identity. Recheck mip edges and coverage when moving from near to far.

**Failure** a mount accessory showed dark cloth after a dye change. **Offline** back-facing triangles matched the problem area and a geometry-only correction preserved the materials and textures. **Hypothesis** the surface orientation explained the artifact. The dye event alone did not prove a shader cause. Require a matched in-game comparison before declaring the repair accepted.

## Stop or deliver

Reopen original and candidate in separate sessions. Compare slot names, texture path resolution, property types and values, mip layout and intended channel samples. Record checks that the reader cannot perform. A file-only pass cannot establish lighting, wetness, dye behavior, distant detail or streamed loading. On a regression restore the previous matched mesh, material and texture set, then retest one change.
