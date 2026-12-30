# Wilds · NPC costumes, face sharing and cutscenes

Use for an NPC's appearance, including dialogue and event variants. For a Palico or Seikret use [companions and mounts](companions.md). Preserve behavior, voice, held props, action data and unrelated costumes. An NPC's outfit selector may differ from the player's armor system.

## Identify the branch that may change

1. Record patch and language. Resolve the visible name through the NPC identity records. In one inspected family the useful joins were NpcNameData, internal NPC variants, customization entries, variation lists and VisualSetting. Use actual references. Menu order does not determine a file suffix.
2. For every costume and event variant build a table of selected body, coat, face prefab, visible face mesh, hair, glasses and prop roots. Expand nested prefabs and effective patch overrides. Track both the resource list and the path used by the serialized component. Use the matching PFB schema and read every modified object back.
3. Invert the table by asset. **Offline observation.** Eight costumes used the same face MESH. Six reached it through other face prefabs. Two target outfits shared a narrower prefab with an additional NPC variant. Editing the common mesh would have reached all eight. Redirecting only the narrower prefab still included the additional variant. Do not silently include a story actor. If outside scope, find a narrower selector or report the blocker.
4. Choose a distinct replacement path for the target subset. On a copy update all required references together, including the resource table and serialized component fields. Check counts, offsets, unchanged object links and remaining old references by purpose. Test every root against the effective file union. Hash protected resources and compare selected paths. A successful filename substitution is insufficient.

## Retain the sources of movement

Compare the complete hierarchy and bind transforms with the target. Pose the root, neck, head, individual fingers and accessory anchors. Fit footwear against the actual support plane. Compare heel and toe separately while stepping and raising an arm with the original prop. Use [rig checks](rig-and-skin.md). Do not adjust NPC animation, navigation or collision to mask a cosmetic mismatch.

If the replacement body carries the new face, the old face can still provide animation. Keep its actor and controllers live. First try a scoped render or visibility option. **Offline technique for a specific setup.** A separate visual mesh retained the skeleton and controllers while triangle indices were made degenerate within each redundant section. This required matching main and streamed ranges for every LOD. Use only on authorized local working copies with validated index widths, ranges and component ownership. Check that each triangle is in range and has zero area, unrelated sections are unchanged and no other costume references this copy. Renderer, shadow and animation behavior remain unconfirmed until observed. Revert if the controller stops updating.

## Rebind after scene and costume changes

Follow the active actor hierarchy. Distinguish gameplay, preview, event and dialogue instances, including two copies of the same costume. Bind the visible target to the signal source under the same actor. Reject ambiguous sources, changed key order or stale generations. Clear only owned channels on a valid object and never write to an expired reference. If using ShapeKeySystem, apply [expression checks](expressions.md).

Start with a manual blink and an unrelated control vertex. Test automatic paired eyes, a single wink, speech, look direction and an interrupted cutscene separately. For an extra eye or ornament define which movements are linked and what happens when optional eye joints are absent. Test a head-only fallback against turn and gaze separately. Leave the manual controller usable when the extension is disabled.

Ask for a matched target and protected costume at near and far distance, glasses on and off, prop use, walking, dialogue, scene change and return. Report all unresolved variants. Restore the previous visual settings, prefabs, meshes, streams and controller settings as one version.
