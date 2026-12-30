# Wilds · BlendShape, ShapeKeySystem and scene changes

Separate three questions. Does the mesh contain correct displacements? Does the active controller bind the intended channels? Does a live actor supply the appropriate signal? Diagnose in that order unless the evidence already isolates one layer. Use a neutral export, the actual clothing or NPC variant, an authorized source model, the installed controller version and a scene trace when available.

## Prove that the keys travel with the visible mesh

- Preserve the artist's keys before posing or simplifying. For each relative key evaluate neutral and deformed coordinates in the same final space and subtract. For grouped morphs multiply weights along each path and add vertex contributions. Reject cycles and separate material-only actions. Exclude unrelated overlay and outline geometry from correspondence. Account for duplicated UV seam vertices and material splits. Check eyelids, mouth interior and any attached liner independently.
- Establish the active prefab and part for each body type or costume. A face can be hosted on a body or waist mesh. A visually hidden original face may still supply the animation. Removing its component can remove the source. Audit other users of shared resources before changing references.
- Select an exporter with explicit shape support and record its version, normal mode and streaming behavior. Export two small asymmetric keys and an unaffected control. Reopen the actual MESH with shape import enabled. Record ordered key names, affected vertices, signed deltas, range and maximum residual per key. Validate base geometry, normals, skin, LOD ranges and any paired stream independently. Do not import Rise packing assumptions.
- **Offline negative control.** In a synthetic Wilds MESH 241111606, exchanging two shape name remap entries left both names and the neutral geometry readable but swapped the moving regions. Compare the displacement field under each name. Ignore small quantization noise only with a documented tolerance based on a clean round trip.

**Tested tool profile.** [RE Mesh Editor BlendShape](https://github.com/Dimcirui/RE-Mesh-Editor-BlendShape) 0.75.2 and Blender 5.3.1 preserved the two displacement fields on the single-LOD static control. Enable shape export, loop splitting and Keep Custom Normals for this probe. Reopen with shape import enabled. The nine source vertices produced twelve rows. Verify every split copy. Normal fidelity, skinning with shapes and actual engine playback require additional tests.

## Resolve the controller actually in use

**Offline observation from ShapeKeySystem 1.31.0.** Recheck the installed adapter and schema on upgrades. A hunter binding selected by part and layout fingerprint could resolve to a user preset ahead of the packaged mapping. A test with 22 exported keys drove 14 automatically. These counts and identifiers are specific to that setup. LuaBoneSystem channel names from Rise do not establish Wilds bindings.

1. List the effective loader, controller, extensions, user overrides, active model, part and layout in the current scene. If unavailable, prepare an offline mapping report and request the missing log or key list. Do not install or replace dependencies without permission.
2. For each variant use the adapter's own part resolution and fingerprint routine against the final ordered layout. Record the input name, resolved alias, actual mesh index, driver, value range and owner. Check index bases when crossing script and native APIs. Reject duplicate or stale mappings. A count or a fingerprint alone cannot prove correct displacements.
3. Trace the winning profile and its source before editing the shipped preset. With permission compare a clean temporary profile against the user's existing one. Preserve user files. Recompute the binding after moving the face to another slot, even when names are identical.
4. Test one manual key at a time, then automatic blink, speech and combinations. Verify readback if available. If manual works but automatic fails, trace the signal and writer order. If neither works, check visibility, instance, layout and mesh first. Avoid multiplying the strength of every eye action to repair one blink.

## Build a reversible scene controller

Use this as a **design to test**, not a guaranteed callback order. Build a small event replay before connecting to a live adapter. Include simultaneous actors sharing the same model, a recycled object ID and an interrupted load.

| Condition | Required behavior |
|---|---|
| Loading, release, missing target or invalid handle | Stop writes. Drop cached pointers, acquired state and pending inputs. Never clear an object through an expired handle. |
| New scene, actor, equipment or mesh generation | Resolve within that actor's hierarchy. Require a unique ready target, matching ordered layout and known owner. A model name alone is insufficient. |
| First stable binding | Initialize only channels assigned to this controller to their agreed neutral values. Discard old signals. With a neutral-first policy, start driving on the next valid sample. |
| Active | Use fresh signals from the same actor and scene. Clamp each channel to its contract. Coalesce repeated callbacks for the same frame and instance. Do not synthesize dialogue from missing input. |
| Input loss or manual takeover | If the live target and ownership remain valid, release the driven values to the agreed neutral state on signal loss. If another writer owns them, stop writing and relinquish the binding. Revalidate on return. |

Separate a visible menu from actual loading. A companion or NPC may have a different facial signal and readiness path than a hunter. If several faces match, trace the common actor ancestor. Never take the first global result. Test a sustained closure and a deliberate long blink before choosing any stuck-eye timeout. Apply a timeout only if the source shows a specific failure and its cost is acceptable.

Log scene, instance generation, binding source, channel ownership, readiness transitions, write count and sampled input/output without account or save details. A trace can distinguish never-ready, rejected layout, missing signal, overridden value and a stale write. It cannot confirm visible animation. Ask for matched clips of menu, gameplay, dialogue, cutscene, costume switch and return. On regression restore the prior mesh, paired files, mapping and extension together. Leave unrelated controllers and user presets intact.
