# Rise / Sunbreak · EFX, UVS and prefab providers

Use for a native visual change, a missing effect or a crash after editing a provider, sprite or effect. Keep the last usable package and the first failing version separate. Establish patch, weapon, alternate appearance, effect type and desired exclusions. For Lua timing see [action effects](action-effects.md).

## Find the smallest safe scope

1. Trace the action and branch to a direct effect request or relevant shell, then to the provider prefab (PFB), element ID, EFX path, group and dependencies. Record anchor, rotation, scale, timing and which layer supplies each. Inspect a separate impact and ordinary-hit route. Protect all original gameplay, collision, sounds and unrelated effects.
2. Build reverse references from the available data, including alternate weapons, shared impact groups and the same path with a different group selection. Ask which **consumers** change under the proposed edit. A private copy reached through a shared entry is still shared. A new entry that nothing requests is unreachable. If one move alone is requested, preserve all other resolved paths and content. If there is no safe routing boundary, keep the shared resource intact.
3. Separate one master cue per attempt from one child per actual contact. **Historical example.** In a charge blade profile the large release and subsequent bottle impacts used different shell families. Pre-scheduling the whole visual fan on every impact would multiply it. Keep the master on the release, local accents on actual impacts. Compare the smaller discharge, different bottle types, reduced counts and slopes. A fixed visual sequence is only an approximation.
4. First use an unmistakable change to one existing emitter in a versioned local test. Keep negative-control actions, sounds and ordinary hits unchanged. Record the actual installed digest if available. Compare route, scale, coverage and timing separately. To widen a field without enlarging each flower, adjust emission positions or spread and verify action and provider multipliers before scaling the sprites.

## Validate a decoded graph

**Offline profile.** One Sunbreak family uses PFB 17, EFX 2818730, UVS 7 and TEX 28. Verify each active revision. A version-aware library such as [REE-Lib](https://github.com/kagenocookie/RE-Engine-Lib) needs matching type information for serialized objects. Inspect a no-edit round trip. If a serializer cannot preserve the relevant records, compare inventories only and record what is missing.

- **PFB.** Read the entire object graph, including RSZ and element arrays. Check the resource table against the actual serialized path fields. Validate offsets, array counts, unique IDs within their namespace, GUID uniqueness where required, and that each intended request resolves to the right destination. If cloning an element, isolate its editable arrays from the source. Rebuild tables and alignment with a compatible writer. Confirm existing entries are unchanged. A string search is insufficient.
- **EFX.** Inspect the referenced group, parents, child lifetimes, emitter types, blend and orientation flags, delays, limits, transform modes, material or model references, UV sequence selection, bounds and resource list. Keep the chosen template's flags consistent. Mute a layer for diagnosis before increasing brightness or opacity. Verify the effect remains within its culling bounds throughout motion.
- **UVS.** Parse frame counts, table spans, rectangles and cutout flags together. In one observed v7 cutout layout each frame had eight polygon points in its own atlas rectangle. Preserve winding. Check finite coordinates, positive area and every point against that cell. A flag that requires a contour with no point data is a mismatch. Other templates may omit contours. Avoid applying an animated sequence to a static cell without verifying the emitter mode and valid index range.
- **Texture path.** One tested Rise family reserved 256 bytes for a UTF-16LE path including its terminator. Measure encoded length, keep the slot width, terminate correctly and preserve the remainder according to the template. An abbreviated string with a shorter file can still decode but violate this contract. Verify the resolved TEX, alpha and color handling. Do not force that length onto a different family.
- **Staging.** Resolve dependencies against the selected package plus verified unchanged stock files. Separate missing, intentionally stock, ambiguous and unknown. Check exact logical names, target suffixes and normalized installation collisions. A manifest can show internal consistency but cannot prove an actual binary round trip.

**Offline EFX control.** For Sunbreak 2818730 a synthetic parent with two entries in one group and a PlayEfx reference to a separate child survived a library readback. Independent byte inspection found PlayEfx type 123 and Life type 86, without the individual size words seen on the corresponding Wilds attributes. Treat these as version checks. The library also distinguishes an earlier Rise revision, 2621987. Select by the actual target.

Resolve the logical child path under the correct effect revision and inspect the child independently. The reader rejected an out-of-range group member but accepted a missing child paired with a reversed appearance range. Verify the expected Appear, Keep, Vanish and KeepHold ranges against the intended template. This test did not establish engine behavior for reversed ranges.

**Offline UVS control.** A synthetic two-texture UVS 7 used a string table instead of the fixed path slot above. On a no-edit write the library added one trailing UTF-16 null code unit. After decoding, the observed fields matched. Establish the layout before imposing a file length. Check sequence starts against the intended ranges, frame-to-texture indices against the texture count and logical references against the target resolver. A reader accepted an out-of-range texture index and a cutout outside its own cell. Test both deliberately in isolated original samples.

A minimal audit starts at every requested and protected root. Track visited (asset, group) pairs per root, detect cycles on the current path and keep the full consumer list even when nodes are shared. Compare effective before/after resolutions and content digests at every leaf. Reject unintended changes on a protected path even when the filename is unchanged. Report one witness path for each conflict.

## Isolate the first failing stage

| First symptom | Narrow comparison |
|---|---|
| Before title | Restore the baseline. Inspect early resources such as UVS layout, path width, frame bounds and cutout data. A path in a dump is a lead. |
| Entering a training area | Inspect newly loaded PFB objects and RSZ offset alignment. In one failed build the object read failed at an unaligned start. Rebuilding the graph and restoring 16-byte alignment fixed offline parsing. These changes do not isolate a single cause. |
| Only on a branch | Follow the exact request to the selected group and alternate provider. Compare the adjacent action and stock visual. |
| Delay after an otherwise successful move | Inspect child starts, expiration, repeated bursts and downstream shell effects. One historical crash persisted after removing an added sound. Rolling back the later visual family restored operation. The offending parameter remained unknown. |

Use a matched rollback set. Never deliberately reproduce a known crashing package on a live save. After offline checks, request title, training, ordinary swing, target move and recovery in order on a safe candidate. Record which stage the user actually confirmed.
