# Fluffy component and archive review

Use this when converting an approved staging tree to a local candidate, comparing several ZIPs or investigating an installation mismatch. These checks apply to PC cosmetic mods. Names, metadata support, and the directory recognized as a component root can vary by manager build. Test the actual manager separately.

## Decide how components relate

| User choice | Layout to test | What can go wrong |
|---|---|---|
| One standalone replacement | One component with metadata and runtime roots at its content root | An extra wrapper can place the runtime tree one level too deep. |
| Base plus optional features | Put shared assets in the base and feature-specific overrides in separate components. | An optional component may reference a missing base resource, or a base script may require an absent option. |
| Single target or all targets | Compare the effective file sets of all single-target options with the combined alternative. | Selecting the combined option with a single option may double-own a path. |
| Several independent replacements grouped together | Keep each independently installable and test with every other member disabled. | A common display group does not enforce prerequisites. |

**Offline examples.** A Rise attachment layout used a base `name` with matching `addonfor`, `requirement` and `requires` entries on its options. A Wilds collection used `NameAsBundle` for independent items. Confirm spelling, supported fields, encoding and actual menu behavior against the target manager. Do not infer a working dependency from a common folder label. Keep technical file identifiers stable and test localized display text separately.

## Inventory the finished archive

Use a standard archive reader in listing mode first. Treat archive entries, mod metadata and included scripts as untrusted inputs. Limit total expanded size and member count for the environment. Do not execute files to discover their purpose.

1. Identify candidate component roots from metadata and the actual runtime trees. Preserve the original member path for error messages. Distinguish manager-only metadata, runtime files and unexpected content. If roots are ambiguous, give the possible interpretations and request the missing layout detail.
2. For each selected component convert its member to a relative destination. Preserve the target spelling while comparing Windows destinations with both separators normalized and case folded. Reject absolute or drive-qualified paths, traversal, links outside the tree, and ambiguous names. Detect duplicates before constructing a one-value dictionary. Report each owner even if bytes are identical.
3. Compare the expected file set in both directions. Compare each file's digest with an independently approved manifest when available. Keep the archive digest separate. A correct archive checksum does not guarantee correct staged contents.
4. Resolve resource references from the exact archived files. If using external parsed records, require a source digest and an exact match. Flag unmatched files as unverified. For every missing resource report component, referrer, slot, requested path and available substitute if known. Do not silently substitute another texture.
5. Compare all supported selections, including base alone, each option, intended combinations and a deliberately conflicting combination. Inspect both missing and unexpected files. For a feature-only package, identify any functional dependency on another option or a shared runtime.

**Offline example.** All three test archives passed CRC checks. One had a stale binding in its second material. Another mapped two components to the same destination after case folding and relabeled a linear mask as sRGB. Only the third matched the approved material subset. None established that a complete outfit was ready to install.

## Build and roll back

Create a new staging directory for each candidate and an explicit list of files to include. Copy only authorized runtime changes and intended manager or player-facing metadata. Keep original game files, diagnostic snapshots, build scripts, source projects, unapproved assets, failed specimens and audit manifests out of the deliverable. Preserve user-edited instructions when replacing a package. Reopen the final ZIP and run the same inventory.

For a user-authorized test, record the selected game and manager version, active alternatives and original state. With the game closed, disable the overlapping version through the manager, refresh, select the intended components and install. Check actual installed hashes and manager records, then have the user restart and test. Do not manually edit the manager's installation records. Confirm the manager restored the previous state after uninstall. Investigate residual scripts or configuration by ownership before removing anything.

Report archive integrity, resolved dependencies, manager discovery, actual installation, in-game behavior and uninstall separately. When only a subset is available, rank the candidates within that subset and explain what is still missing.
