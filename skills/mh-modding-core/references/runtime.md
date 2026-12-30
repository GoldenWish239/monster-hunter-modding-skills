# Cosmetic events · REFramework and offline replay

Use for a visual response to an action, a successful counter, a buff change or a weapon transition. Keep combat state read-only. Never change hit detection, damage, gameplay timing, networking or protection systems. Use a permitted local setup. A replay with an external Lua interpreter requires no game or loader installation.

## Choose the smallest implementation

- If the stock cue already starts, moves and ends correctly, inspect the native provider graph first. Find all other consumers before redirecting a resource.
- Use a conditional cosmetic controller when the native event is broader than the requested condition. Check the actual visible equipment and actor. If the only reliable signal identifies a whole weapon class, disclose the scope and withhold an exclusive change.
- For a fixed-size dial or vignette use a screen layer. For a depth-tested object choose an evidenced world-space route. See [Coordinates and lifetime](spatial-effects.md).
- Check the user's dependency preferences before choosing a renderer. For screen cues, try the built-in REFramework drawing API first. If it falls short, document the specific limitation before adding an optional plugin. An installed plugin does not imply a preference for it. Test the plugin-free path separately when claiming support for it.
- Record the game update, REFramework build, plugin dependencies, asset revisions and exact deployed script digest. The installed copy may differ from both the authoring script and the release archive.

## Separate adapters from decisions

1. Check the [REFramework project](https://github.com/praydog/REFramework) and [callback documentation](https://cursey.github.io/reframework-book/api/re.html). Probe the available Lua version and optional modules in a permitted environment. Inspect the installed type database or object explorer for the current game's manager, local actor, visible weapon, motion layer, node, frame and result signals. Resolve exact overloads. Verify each return type, units and lifetime. Never transfer method names between games without evidence.
2. In a project-local staging copy, keep a small reader that turns live state into numbers, strings and booleans. Wrap uncertain API reads in protected calls. Preserve false, zero, absent and error as distinct values. In Lua, zero is truthy. A common bug is losing a valid false via an `and ... or ...` fallback. Use explicit branches. Copy vector values now, never retain a transient pointer as history.
3. Use an observed update callback to sample once per logical update. Count callbacks and actual state changes independently. `re.on_frame` is a candidate for polling. Validate any `re.on_pre_application_entry` phase against the target game before relying on its ordering. Keep `re.on_draw_ui` for controls, even with the menu closed the event logic must work. Register cleanup with `re.on_script_reset` if available. Do not start with a high-frequency hook when a sampled state is sufficient.
4. Put decisions in a function of previous state and the current sample. Return updated state and an ordered list of cosmetic commands. Make rendering, optional requests and log output separate consumers. A missing overlay must not disable an independent native trail. Never suppress the game's original call.
5. Test the decision module with a compatible Lua runner or a host such as Lupa. Supply plain tables and a recorder instead of game objects. Log exact command records, including order, time, owner, position and stop reason. Reuse this module when attaching a verified live adapter. Keep third-party tools and test logs local.

## Specify the event before coding

| Record | What it must disambiguate |
|---|---|
| Owner | Scene generation, local actor instance, weapon instance, appearance and current variant |
| Attempt | Motion bank or family, motion identifier, branch or node, entry serial and termination |
| Clock | Animation frame for authored cues, logical update tick for duplicate samples, a verified elapsed clock for independent tails |
| Evidence | Attempt, success, failure, contact or refresh. Name a negative control with a similar motion. |
| Multiplicity | Once per attempt, once per actual impact, or continuously while active |
| Output | Source anchor, following or frozen transform, start, end, cancellation and restoration |

**Offline design.** First capture successful and failed attempts without rendering. Align the event log and user video on a distinctive visible frame. A track key is a scheduling clue. Hit stop, animation speed, skips and branches can move the on-screen result. A frame number from a different script build is insufficient.

- Establish a baseline on first observation. A sustained true flag is not a fresh success. Where a rising edge is required, require an observed false followed by true for the proper owner and eligible branch. An unknown sample breaks adjacency unless a separately verified event identifies the result. For simultaneous branches track independent signals.
- For a time cue test `previous < cue <= current` on the same continuous attempt. Define first-sample and maximum-lateness policies. Avoid equality on fractional frames. Use observed entry or a reliable serial for re-entry. A small blend correction is insufficient to grant a second attempt. A long unresolved gap requires re-baselining.
- For a cue requiring both confirmation and timing, latch each fact only inside its allowed window. Emit when both hold, mark it consumed **before** handing it to a sink and retire the latch on exit. Do not turn a dropped request into a delayed hit. A refresh of a positive timer can be distinct from initial activation. Verify how the timer decays.
- Key one-shot state by owner, attempt and event kind. A child burst needs a separate stable impact or shell identifier. Multiple contacts can share a tick. Deduplicate repeated callbacks per logical event without discarding distinct children. If no reliable child identity exists, report that limitation. Avoid one global cooldown.
- Process cancellation, loading, unequip, invalid owner, feature disable and script reset even when the cue is inactive. Cancel scheduled work, drop stale samples and restore only still-valid owned changes. Clear pools and old generation keys. The same object address may recur later.

## Test a screen cue from the actual delivery file

For a cosmetic overlay, give the artist a manual preview that uses the same renderer as an automatic event. Keep separate counters for previews and confirmed live events. Expose a short status such as waiting for actor, unsupported weapon, missing signal or drawing unavailable. Let the preview run without an actor. Clear a live cue on owner loss. State whether a manual preview is allowed while automatic effects are disabled.

1. Check the current [drawing API](https://cursey.github.io/reframework-book/api/draw.html) and [UI API](https://cursey.github.io/reframework-book/api/imgui.html). In one REFramework interface, `imgui.get_display_size()` returns a vector with x and y, and colors use packed ABGR. Test a colored asymmetric mark before drawing the full effect. Scale by the usable viewport, protect a central aiming region and verify the result with the menu closed.
2. Load the **packaged Lua bytes** in a clean test host for code you control. Substitute only the documented callbacks, a controllable clock, mock objects and a draw recorder. Fail on unexpected global writes. Advance time at multiple rates. Capture primitive coordinates, opacity, call count and lifespan. Check a missing renderer, a lost actor, a disabled feature and teardown. A mock returning exactly the expected fields cannot verify a real SDK binding.
3. **Offline observation.** Filling an arc with one line per pixel caused the draw count to grow with resolution. Use a bounded segment count with adjacent inner and outer points joined as quads when available. Test a simpler outline fallback. Compare captured frames at the same age and resolution. Measure frame time separately in game.
4. If preview works but the event count stays at zero, inspect the active owner, signal and timing window. If the count increments but the preview also fails, inspect callback registration, draw support and viewport first. If both work separately, check cancellation, overlap and cue age at the next rendered frame. Remove the single test component and verify the baseline returns.

### Check legibility during motion

**In-game observation.** In a Wilds overlay test, the main shape was visible while fine details and spacing were hard to read during play. A dark preview had concealed the problem. The revised overlay displayed in game. Score the main silhouette, secondary details and timing independently.

Compare the same elapsed instant at native screen scale over light and dark backgrounds. Watch the full sequence at normal speed during a busy attack. Give small highlights a contrasting edge and a solid core. Build an orbit from strips with measurable thickness. Use separation, vertical offset and a shared arc to show the relationship between two shapes. Test a slightly longer hold independently of the trigger. Recheck the aiming region, overlapping HUD and a rapid second event. These are revision options until tested in the actual scene.

## Make a replay that can fail

Capture the smallest trace where expected and observed behavior diverge. Remove personal identifiers. Create a control trace by changing one variable. Check both event counts and ordered IDs. Assert no writes after teardown, bounded queues and no surviving owner references. Exercise initial true, false → unknown → true, failure, success before and after the cue, held frames, skips, interrupted recovery, repeated action, simultaneous contacts, a second actor, same ID in a new bank, load and return. Inject absent interfaces and rejected requests.

Track **sampled → eligible → command → accepted → visible** separately. Only the last requires matching visual evidence. For frame-cost work count lookups, calls, allocations and peak live objects per update. Cache type lookups only for their valid lifetime. Log transitions and bounded diagnostics. Revert the controller and any paired override together if the baseline changes or a failure cannot be isolated.
