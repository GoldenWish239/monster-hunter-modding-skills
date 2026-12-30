# Rise / Sunbreak · Palico and Palamute cosmetics

Use for a buddy's head, body, equipment or mounted display. Confirm slot, appearance overrides, actual model, active prefab and visible parts. Keep the original AI, movement, attack, weapon and riding behavior. A second buddy in the same party is a useful negative control. For cross-game scope, mh-modding-core has a separate actor guide.

## Palico · invisible or stretched replacement

1. Map the visible parts before binding. One successful arrangement used the helmet as the visual carrier and a body placeholder retaining the required skeleton. Determine whether mixed equipment can expose both bodies or neither. Retain necessary materials and controllers. Keep any validated placeholder small and inside the intended bounds. A distant triangle can distort culling.
2. With dynamics disabled, rotate head, body and tail independently. If missing or displaced, compare **full** local, world and inverse bind matrices with a matching reference, including units and basis. A translation-only dump can conceal scale and rotation. An observed export had a hundredfold scale and a quarter-turn error. Matching the correct source bindings restored visibility on that target. Material changes alone had failed.
3. Require one-to-one names, order, hierarchy and compatible geometry space before restoring reference matrices. Otherwise retarget explicitly. Preserve the exported deform palette and check which skeleton joint each positive weight reaches. Rebuild bounds for actual deforming joints under the target convention. Extra copied boxes can break the reader. See [rig checks](rig-and-skin.md).
4. **Observed failure.** Reusing existing tail joints for an independent ornament distorted it even without a chain. They already received animation. When the format supports it, give the ornament distinct joints under the intended parent. Update parent, child and sibling relationships, palette, remaps and bounds. For active column vectors recompute local bind as inverse(parent world bind) × desired world bind. Subtracting translations alone only works for the corresponding identity basis.
5. Restore dynamics only after rigid and skinned checks pass. Validate the actual prefab's chain reference, endpoint, node sequence, settings and parent anchor. See [Chain checks](chain.md). Compare idle, running and switching equipment before accepting.

## Palico · decide how the face moves

Inspect actual weighted joints, expression group geometry, material switches, shape names, prefab components and motion tracks. Eye or mouth joint names alone cannot establish animation. In one offline comparison a single-group helmet lacked the face controller of a multi-group design. Neither used BlendShape. The parameter data described blink timing while action tracks selected named parts. Adjusting blink intervals cannot create missing geometry.

Decode track labels with the correct string table, enumerate every requested part and compare with available groups. A sample reference can itself omit a group used by an uncommon action. If only an eye texture change is requested, first verify its active override, emissive companion and quality variants. Keep material edits separate from controller changes. Test blink and action expressions independently. Do not assume the hunter LuaBoneSystem route applies.

## Palamute · riding and late attachments

- Resolve each local buddy slot independently. A sampled Rise adapter used the current player's index and buddy order through the otomo manager. Verify the actual API and identify the active body model. A nearby dog, a mount flag or a weapon category alone is insufficient.
- Preserve the rider socket, reins, gear logic and original objects. For a replacement that hides gear, capture the previous visibility of each owned renderer. Restrict suppression to the matching outfit and instance. Recheck late-created attachments. On equipment change restore the previous value on the same live object. Drop expired handles without writing. Do not blanket-enable unrelated children.
- Check the relative rider pose in a turn and a pitch movement. Pose the mounted weapon separately. Use the current joint transform for a moving ornament. Use a copied release point for detached particles. See [action effects](action-effects.md).
- **In-game case and offline controls.** A riding burst misfired when inferred from lateral motion. A more selective design required a recent drift followed by the correct release clip. The dismount signal could lag. Explicit exit and cancellation states cleared pending work. Consume one burst per valid transition. Test a normal turn, stop, canceled drift, drift release, dismount during charge, second mount and other buddy. Do not reuse the original project's clip numbers without evidence.

Keep a known-good head, body, prefab, chain and script baseline. For a regression disable one new visual owner at a time, recover the prior matched set and confirm original movement and gear display on both buddies.
