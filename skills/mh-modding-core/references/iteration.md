# Make an iteration reproducible

Use after a first local build, a failed load, a version fork or a handoff. Keep this information in the user's private project. A public bug report should contain only the minimum sanitized evidence the author may share.

## Identify what was tested

Track the game build, target item, component version, enabled options, installed file digests and exact test scene. Archive name, displayed version and script banner can disagree. Compare the installed bytes to the work tree and release candidate before changing code. A historical success belongs to that specific combination.

Lock accepted features separately. For example, when grip and sheath fit pass and the new material fails, keep the accepted mesh fixed and compare material dependencies. If the mesh and material table changed together, restore a compatible pair before isolating a field.

## Align a clip with a measurement

Start with what the user has. Mark the first visible fault and one good frame in the same attempt. Use presentation timestamps for variable-rate video. Record any cut, slow motion, crop or mirrored view. Label the affected side in actor space. If there is no log, propose the smallest additional observation that separates two explanations.

Where logs exist, match a distinctive visible transition to an observed state change and check a second landmark later in that attempt. Keep video time, animation frame, simulation update and probe time in separate columns. Hit stop can hold animation while the camera moves. Dropped samples or an edit can invalidate a constant offset. If alignment is ambiguous, report a window and avoid changing a trigger by a guessed frame count. Compare the installed component version before combining different clips.

## Reproduce the first symptom

| First observed problem | Inspect first | Smallest informative comparison |
|---|---|---|
| Manager cannot see the item | Game selection, component root, metadata, encoding | A known recognizable entry in the same manager build |
| Title or save loading stalls | Last working build, installed differences, missing resources, incompatible tables | Return to the working baseline. Check corrected files offline before another user test. |
| Preview works but entering a scene fails | Prefab, streamed assets, missing dependencies, alternate instances | Trace resources loaded only by that scene. |
| Mesh deforms only while moving | Bind matrices, palette and helper weights | Rotate one driver with other drivers neutral. |
| One camera distance fails | LOD/group records, mips and companion streams | Compare the two adjacent levels around the transition. |
| Change seems absent | Actual installed paths, alias selection, stale configuration | Check one verified visible change on the intended item, with a control item. |

A log line that also appears in the working baseline is weak causal evidence. A crash-stack name can identify a subsystem without identifying the damaged file. Record an observed recovery separately from a proposed explanation. Never repeatedly load a known-bad package just to collect more examples.

## Record a compact handoff

~~~text
Target / game build / scope:
Reference and candidate identities:
Authorized inputs and output area:
Accepted features and matching dependencies:
Changed files and intended invariants:
Offline checks, negative controls and omissions:
First failing stage, reproduction and control:
In-game observations by scene and version:
Open hypotheses and evidence against each:
Last usable combination and rollback:
Next experiment and stop condition:
~~~

For screenshots, keep the same item, pose, camera, distance, time of day, display and shader settings. For video, align one visible event with the corresponding game event. Recording timestamps and action frames can diverge during slow motion, pauses or uneven capture. For logs, excerpt only relevant events and remove names, absolute paths, identifiers and chat lines.

One agent can own the full sequence. When splitting work, name a single writer per output, share only the relevant profile and evidence, and assign verification to a fresh context where possible. Keep answers and prior conclusions out of a blind trial. Track how much material was actually loaded and which searches had to be repeated. Save a short state summary when switching tasks.
