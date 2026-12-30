# Non-player cosmetics · scope and instance ownership

Use before modifying an NPC, companion, rideable actor or its attachments. Ask which appearances may change, whether a whole costume is required, and which parts must retain their original behavior. Record the game and build. Work with authorized local references and staged copies. Keep equipment ownership, AI, collision, movement, rider placement and combat unchanged.

## Prove the scope before choosing a file

1. Enumerate visible names and internal actor variants independently. Include menu previews, alternate costumes, story instances, companions in different slots and any documented defaults. Keep unknown usages visible in the report.
2. Follow each root through customization records, visual settings, prefabs, component references, base and stream files, materials and controllers. Draw one row per root and part. Resolve base, patch and selected package overrides in their actual precedence. Do not merge records field by field unless the resolver really does so.
3. Work backward from the leaf. List **all** known users of every proposed edit. Compare the desired set to the users at each branch. Prefer a branch that covers just the requested set. A new asset path alone does not isolate an override if a shared parent selects it. If the only writable branch affects protected actors, decline that edit and identify the missing independent selector.
4. Simulate the entire replacement before writing. Compare the resolved part path, digest, component ownership, all LODs and dependencies for every protected root. Keep a witness path for each unintended change. A table entry that no active object consumes is ineffective. Flag mismatches between resource listings and serialized fields.
5. Test partial equipment. Swapping a head without its paired body must not leave a duplicate face or an invisible actor. Require matching parts, design an explicit fallback or narrow the supported combinations. List any item visibility settings and conflicts.

## Replace only the visual owner

Preserve the original skeleton, controllers, attachment parents, animation signals and any separate face driver. Start by adding a visible marker without hiding anything. Establish that it follows the right object in a posed test. Then suppress only the redundant geometry through the smallest proven visual control. Recheck shadow, fur, outline, accessories, cutscenes and distant levels separately. Moving unwanted geometry far away can corrupt culling bounds.

For a runtime approach, build an adapter around complete or explicitly partial scene observations. Track scene generation, actor instance, equipment generation and renderer handle with its own lifetime. A slot number or model name alone is not an identity.

- Resolve parts within the owning hierarchy. Require a unique match. Skip ambiguous or unready actors. Look again when delayed children appear.
- On acquisition record the original per-renderer value once. Skip already correct values. Write only the channels the user authorized. Record the value actually applied. Another writer changing a value is a reason to stop and reassess ownership.
- When an outfit no longer qualifies, restore the captured value only on a still-live object whose identity and last owned value agree. Never force all renderers visible. On unloading or object replacement, discard stale handles without writing to a recycled address. A temporarily incomplete query is different from an authoritative despawn.
- Test a second actor with identical part labels, a hidden item at baseline, removal, object ID reuse, scene reset and manual disable. Re-run a repeated update to ensure it produces no extra mutations. For action cues see [runtime checks](runtime.md).

## Measure attachment behavior

Use one world convention and common units. For active column transforms, record the approved relative pose A = inverse(W_socket) × W_attachment. In a new pose compare the evaluated attachment with W_socket(now) × A. Measure translation error and angular difference on the proper rotation component. Check at least three non-collinear landmarks when scale, roll or mirroring is uncertain. Parent inverse matrices and local offsets can cancel at rest. Try turn, pitch, roll and translation together before accepting the binding. See [skin and bind checks](binding.md).

On a mount, use a rider or a clearly labeled proxy with seat, knee and hand markers. Measure clearance to moving tack, bags and weapon storage. Keep independent samples for the protected actor. Preserve an unmodified scene and verify after reopening. A matching static bind, a posed proxy and a running game answer different questions.

**Offline regression.** A saddle parented to the armature object preserved its initial world transform and passed both neutral poses. On a turn, the seat stopped following the animated withers. Restoring the evaluated bone socket fixed all five sampled poses. A second mount shared the body mesh yet retained its own evaluated transforms. Check both the shared data and the per-instance attachment hierarchy.

## Handoff

List affected and protected roots, remaining unknowns, visual data changed, preserved behavior, fallback, and an ordered test sequence. Restore the matched resources and release owned overrides together. User confirmation of a single riding pose does not settle dialogue, distant LODs or other equipment.
