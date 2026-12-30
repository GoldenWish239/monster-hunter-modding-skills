# Measure paired geometry

Use this for two meshes that must fit together in a known pose. A scabbard needs both an interior and a mouth for an interior-clearance test. If the target uses a solid decorative shell, a hidden blade or alternate visibility groups, first establish what is actually visible. Never excavate a solid shell based only on a triangle overlap report.

## Establish the pose before diagnosing the shape

1. Save an untouched source and work in a new file. Inventory each part, level of detail (LOD), visible group, material and attachment. Identify the corresponding closed-pose pairs. Test mixed levels too if the two parts switch independently.
2. Record the length unit, coordinate axes, handedness and a reference frame for each part. Use an actual attachment, marker or rest transform. A bounding box center is a poor estimate of a grip or pivot. Check that the front, edge and roll agree in two views.
3. With column vectors, let `S` be the source object's world matrix, `A` the world matrix of its current attachment and `T` the desired attachment in the same convention. Place it at `T × inverse(A) × S`. If the origin is the attachment, this reduces to `T`. For a parented object solve its local transform against its evaluated parent. Do not apply the correction to both the vertices and the object.
4. For comparisons, bring each evaluated vertex into one measurement frame with `inverse(frame_world) × object_world × vertex_local`. Use the same pose and unit conversion for both parts. Check full matrices, including scale. Report unresolved attachment or pose data instead of centering the pieces independently.

## Use two complementary tests

**Surface intersections.** Triangulate the evaluated surfaces. Use a bounding volume hierarchy to identify candidate face pairs. Confirm crossings with triangle tests and identify the parts, materials and affected region. Touching, coplanar overlap and an intentional seam may need a separate tolerance or classification. A body can lie entirely inside another without any intersecting triangles.

**Interior clearance.** Choose stations along the blade, including the throat, changes in curvature, the tip and any suspect LOD transition. Use a stable cross-section frame. From a point known to lie within the blade and the empty cavity of the sheath, cast the same ray separately against the blade and the lining. Record the first valid outward blade distance and the first inner-wall distance.

    directional gap = inner-wall distance − blade distance

Measure both sides and several radial directions. Count missing hits, intentional openings and invalid origins separately. Near concave regions, a ray can hit a different wall or multiple layers. Inspect those hits before trusting the sign. Compare the same stations and directions before and after a change. Report sample count, minimum, direction, location and units. A radial gap differs from shortest surface distance. Denser sampling improves coverage but cannot establish complete clearance.

## Localize a correction

- If the same error appears across all levels, check alignment and unit conversion first. If only one level fails, compare corresponding sections at the same physical location. Vertex indices need not correspond between levels.
- When the interior alone is wrong, isolate vertices used exclusively by the lining. Protect vertices shared with the rim or exterior. Restore a section from a known-good profile in the same frame or rebuild just that section. Check wall thickness, winding, face degeneracy and new self-intersections. Preserve the grip, external silhouette, material assignments and unrelated parts.
- Save a new version, reopen it in a fresh process and rerun both tests. Compare original and corrected coordinates for every protected region. Supply a negative control such as a missing distant part. A check that cannot detect a deliberately broken pair is inconclusive.

## Compare exports without relying on vertex numbers

Writers may split a shared vertex at a UV seam, a hard edge or a material boundary. Inspect the actual output for index limits. For geometry equivalence, group by part, level, group, submesh and material. Compare **oriented triangle corners** with position and each UV layer attached. Allow cyclic rotation of the three corners, keep reversed winding distinct and retain duplicate counts. Set separate tolerances from a no-edit round trip. A nearest-position match alone can conceal different corner UVs. Validate normals, tangents, skin weights and rig relationships separately when present.

**Offline example.** In an original two-level practice model, the close view was clean while the distant lining crossed the blade. One interior ring was corrected. Both levels then had zero detected blade-to-sheath crossings and about 3 mm minimum sampled clearance. This is a measurement of that model, not a recommended clearance. In another export probe the author and readback vertex totals differed despite matching oriented triangle corners and UVs.

**Limits.** A same-tool round trip can hide a shared reader/writer error. Check the exported header and version independently. Real equipment still requires its own file layout, rig, materials, streaming dependencies and an authorized in-game test through draw, storage and movement.
