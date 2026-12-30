# Wilds · diagnose a Chain2 attachment

Use for loose hair, bows, hems and similar cosmetic parts. Start with one moving section and one adjacent section that already behaves correctly. Record the patch, body variants, visible outfit, animation and intended range. Work on copies. A Blender pose can expose a binding defect but cannot certify a game solver.

## Establish what actually runs

1. Resolve each active appearance to its prefab (PFB), component references, MESH, Chain2 and collision shape preset (CLSP), where present. Check both the resource table and serialized component references. Record alternate bodies and shared dependencies. Compare the actual deployed versions if a user provides them. Old physics paired with a new rig invalidates a tuning comparison.
2. Identify other owners such as GPU cloth, constraints, skirt processors or a script driving the same joints. Preserve unrelated components. Test one owner in an isolated variant when that can be done with a supported editor. Avoid restoring a whole cloth stack onto a different skeleton.
3. **Offline profile.** One tested family uses MESH 241111606, PFB 18 and Chain2 14. Verify internal versions. Check the installed [RE Chain Editor](https://github.com/NSACloud/RE-Chain-Editor) or compatible parser for explicit Chain2 support. Round-trip an unchanged authorized matching sample first. Compare decoded records including optional data. If these change unexpectedly, stay read-only. A Rise Chain preset is unsuitable here.
4. Inspect groups, settings IDs, subdata, node counts, terminal hashes, node ranges and references. Check for duplicate IDs, broken ranges and unintended sharing. In a simple unbranched group with N nodes including its tip, resolve the terminal hash uniquely against exported joint names using the target reader. Follow N parent edges to recover the anchor plus N nodes. Reverse to chain order. Verify against the authored path. Stop on missing, ambiguous, cyclic or truncated paths. Verify conventions separately for other modes and subgroups.
5. Pose the anchor and a middle joint separately with simulation off. Check the evaluated mesh and weights by region. A moving bone with zero driven vertices, a moving hairline, a double-driven hem and a detached outline require different binding fixes. See [rig checks](rig-and-skin.md).

## Read beyond the header

The original editor is archived. A tested v14 layout used the version followed by `chn2` and stored a terminal hash without a terminal string. The group terminal, node joint and constraint hashes are separate fields. Preserve sentinel values where expected. Validate record spans against actual table offsets. One reader declared a 120-byte header constant but consumed 128 bytes for v14. A nonzero reserved-field probe also exposed a float write and integer read of the same bytes. Preserve unknown data and reject unexplained changes. A clean two-group fixture with zero padding rewrote identically, which did not reveal that issue.

## Which frame owns the cone?

**Failure, in game.** A character walked normally while hair crossed the face, the hem flipped up and a bow folded. The first limit directions had been authored as identity in the current joint frame. A unit quaternion and a valid file proved insufficient.

**Offline, mode-specific.** On one matching native hair example all 14 measured nonterminal segments were within one degree using the parent frame and none using the current frame. A second sample had 15 of 15 under both interpretations. Other examples included offsets. Use a discriminating donor with different joint rotations and the same direction and angle modes. Some cones are intentionally biased. Do not straighten them all.

For a centered cone, the tested group direction mode was 0 and the node angle mode was 1. For each nonterminal segment use **world bind** positions and proper world rotations from the same MESH. State units, axis conversion and quaternion order. Below, column vectors and active rotations map local into world. Transpose row-vector matrices once at the boundary. Reject zero segments, singular, mirrored, scaled or sheared bases until reconciled.

```text
d = unit(position(next) - position(current))
axis = rotate(unit(q_xyzw), +X)
for frame in [parent_of_current, current]:
    a = rotation(frame) * axis
    error = degrees(atan2(length(cross(a,d)), dot(a,d)))
```

Reject nonfinite and near-zero quaternions. Report non-unit lengths before normalization. Compare rotations by resulting axes for this test, keeping in mind that axial twist matters for asymmetric constraints. For an evidenced parent-frame, circular, no-twist centered cone, set u = transpose(R_parent) * d. The shortest arc from +X is the normalized XYZW pair (cross(+X,u), 1 + dot(+X,u)). At exact opposition choose a documented perpendicular axis with w = 0. Near opposition use a stable axis-angle construction and verify the residual. Preserve existing twist where required. Leave the terminal without an outgoing segment untouched. Store angle limits in the reader's units, usually radians, separately from direction.

Reopen. Compare both frame errors before and after, all downstream nodes, unaffected fields and every body variant. If one shared record requires incompatible local directions across bodies, stop and resolve the sharing before writing. In one offline repair only 16 first-node rotations needed adjustment. Both body variants agreed. This measured alignment, not motion.

## Separate collisions from binding and forces

- A prefab referencing a CLSP does not prove contact. Resolve the preset's joint identifiers on the actual skeleton. Check shape endpoints, radii, offsets, filters, node shape participation and active collision owner. A referenced helper missing on the replacement is a lead to investigate. Do not infer bit semantics from zero alone.
- Chain links and collision records have separate identities. Verify endpoint resolution using the matching format and namespace. Counts alone cannot establish that adjacent skirt strips interact.
- Compare stationary, turning, running, high knee, crouched and mounted poses. For hair add head turns, for sleeves add weapon draw and raised forearm. Sample minimum signed clearance to a known proxy through the motion. Label proxy intersections separately from solver contact. Start a short front strip on a plausible thigh or hip only after testing anchor motion and direct leg influence together.
- Keep a reproducible baseline. Change one axis, anchor, weight region, collision pair or dynamic setting per candidate. Record overshoot and settling after stopping. Restore the matched prefab, rig, chain and preset on load failure or regressions. Request identical in-game views before accepting.
