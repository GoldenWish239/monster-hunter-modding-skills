# Tool selection and offline audit

Use this procedure for PC cosmetic replacements in either game. Start with the narrowest requested operation. Auditing an existing package can proceed without a model editor.

## Establish a capability list

Record each needed capability with a local version, a small test, its result and any missing prerequisite.

| Need | What to try | Evidence before proceeding |
|---|---|---|
| Inspect a package or manifest | Archive reader, hashes, text or structured-data parser | List members without extracting. Identify component roots and compute each final relative path. |
| Inspect geometry | [Blender](https://docs.blender.org/manual/en/latest/getting_started/installing/index.html) with a suitable importer or a format-aware reader | Load a permitted sample, record units, axes, bones, LODs, material order and vertex channels. |
| Write a target mesh | Check the legacy [RE Mesh Editor](https://github.com/NSACloud/RE-Mesh-Editor) format notes or a compatible writer. | Confirm the exact game and revision are supported for export. Reopen a no-edit export and compare its structure. |
| Preserve dynamic parts | Read prefab dependencies and joint names. Check the archived [RE Chain Editor](https://github.com/NSACloud/RE-Chain-Editor) or a compatible fork for the target generation. | Both original NSACloud editors above have ended support. Test the actual build. For an unchanged chain, verify every referenced bone still exists. |

Prefer a locally installed tool that passes the probe. Check documented versions against the add-on's actual loaded modules. If searching online, identify the upstream maintainer, releases, supported games, dependencies and terms. A fork and its parent can differ in write support. Record the URL and revision. When offline or missing a writer, work on a dependency inventory, geometry measurements or a manifest-level check. List what still requires native readback.

## Design the smallest useful script

Choose the user's available language and a documented parser. Give the script explicit input paths, an output directory and an operation such as inspect, compare or build. Write new files only under that output root. Keep baseline and candidate inputs read-only.

For each target component, record its final relative path, effective patch, owning item, other users, material and resource references, geometry signature and digest. Resolve any lower-priority copies before comparing. Keep a separate list of allowed differences.

1. Compare names, counts, parent indices and full local, world and inverse-bind transforms in a common coordinate convention. Compare matrix elements within a documented tolerance derived from round-trip noise. Translation alone misses a scaled or rotated basis.
2. Validate each LOD and visibility group. Check finite values, index bounds in the correct local or global range, vertex attributes, declared material slots, deform indices and normalized weights. Include shadow references and external buffers where present.
3. Resolve each material and texture through the target's actual naming rules. Each edge must reach a staged file or a verified dependency supplied by the current game or a declared prerequisite. Report the referring file and missing target. Unavailable lists make this check incomplete.
4. Compare the final archive to the staged manifest. Fail on forbidden changes or failed invariants. Return a distinct incomplete status for missing evidence. Include a failing fixture and an unchanged control. Printing a mismatch while reporting success defeats batch validation.

## Review a Fluffy candidate

Determine where each component's contents would land after the manager removes any component folder. For a simple single component, its content root should expose the required runtime roots such as `natives/` directly. Preserve the actual game-specific path case. Inspect manager metadata separately from game paths.

Reject absolute paths, parent traversal, unexpected links and duplicate destinations after separator and case normalization on Windows. Check collisions across enabled components and previously installed loose files. An all-in-one alternative and a single-target variant may intentionally overlap. Document the choice and test each separately. Grouping entries in the UI does not establish dependencies.

Keep only required, permitted runtime files and intended package metadata in the candidate. Keep engineering reports and source projects outside. Test archive integrity, reopen the finished archive and compare hashes. For authorized playtests, record what the manager actually installed. Refreshing its list alone does not demonstrate deployment.

## Isolate the first failure

| Observation | Next experiment |
|---|---|
| Manager lists the package but appearance is unchanged | Verify actual installed hashes, equipped appearance override, correct shared model and stale higher-priority copies. |
| Load fails after several edits | Preserve the log, remove the candidate and confirm the baseline. Test one corrected component with its required dependencies. Never redistribute or repeatedly load a known crash build. |
| Object is invisible or stretched | Compare full bind transforms, coordinate scale, bounds, visibility groups, culling and vertex colors before repainting. |
| Only distant detail changes | Inspect lower LODs, streaming pairs and material references at the failing distance. |

Stop at the first unverified boundary. Report which observation would separate the remaining hypotheses. A clean uninstall must restore the prior baseline without erasing unrelated mods or user settings.
