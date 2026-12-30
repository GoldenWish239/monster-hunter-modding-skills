# Wilds · local cue playback and mix recovery

Use for an additional user-authorized sound synchronized to a cosmetic reaction. This guide covers runtime playback. It does not establish a native Wilds bank layout. Reconstruct any native route from the current Wilds build before considering replacement. Never import Rise media IDs or its bank writer assumptions.

## Decide what needs to be heard

Identify the requested cue, success condition, local owner, equipment and scenes. Record the stock sounds that must survive. A weapon-class trigger list can serve other weapons. A static mute can remain active even after the optional script or audio plugin is disabled. Keep the stock route intact unless scope, reversibility and authorization are explicit.

Prefer a small added cue with a verified playback interface. Confirm the installed interface actually supports loading, starting and stopping the selected format and reports failure. REFramework event callbacks alone do not supply a universal audio player. If an extension is missing, keep the logic testable in a mock and describe the missing capability. Do not install a loader or extension as part of diagnosis.

Use only an authorized source. Measure sample rate, channels, signal onset, total frames, gain and overlap on a private intermediate. Compare a dry preview with the intended competing game sounds at a fixed user-selected listening level. Avoid clipping both the isolated transient and overlapping cues. A user request for a more audible cue need not imply quieter speech or global volume changes.

## Attach a short cue to a confirmed event

1. Use [action checks](action-effects.md) to distinguish success from an attempt, a later return hit or a held flag. Assign one logical key per scene, actor, weapon, attempt and cue. Log the trigger time separately from the native visual request. Do not replay a stale confirmation after loading.
2. Prepare resources outside the time-critical callback. Choose a policy for overlap, such as replacing an earlier short cue, allowing a bounded tail, or ignoring identical requests. Handle a rejected start explicitly. Keep the optional audio failure independent of other visuals.
3. Tag accepted playback with a generation. On replacement or stop retire that generation before processing later completion reports. Check current ownership observations even on a stale notification, then discard the stale command. Reject duplicate starts **before** assigning the active serial. Compute media time from a reliable played-frame count and the actual sample rate when available. Document whether a counter measures submitted or consumed frames. A queued command alone cannot anchor an audible beat.
4. Define cancellation and teardown for interrupted motion, lost target, equipment switch, mute, scene change, endpoint loss, script reload and shutdown. Release owned playback handles and clear deferred work. Retain a reaction tail after motion change only when deliberately specified. Repeated stop calls must be harmless.

## Optional ducking requires separate ownership

Ducking temporarily reduces a competing mix. An application session can include dialogue, music and effects. It may also include the added cue. Use it only if explicitly requested and if the target session is uniquely verified and separable. Respect mute and user controls. Never touch master output, other applications or a guessed session. Use a simulated backend for development.

- Record endpoint, session generation, current level and mute status. If identification or initial read fails, bypass the mix change. Capture the baseline once. An overlapping reaction must not multiply an already attenuated baseline again.
- Define envelope attack, hold and release relative to a measured clock. Bound the requested gain. Track the last confirmed write and read it back using an appropriate tolerance. A requested value and an observed value are separate log fields.
- On manual adjustment, a changed endpoint, unknown identity or another writer, release ownership without forcing the old value onto the new target. On an ordinary stop restore only when the original session and last applied value still match. Verify restoration. Use bounded retries only while ownership is certain. If uncertain or restoration fails, disable further writes and report the unresolved level.
- An abrupt process exit may bypass cleanup. Include a recovery note identifying the affected application session and its prior setting. Do not promise that closing the game will always restore it.

## What counts as evidence

**Historical failure.** A controller reported a valid binding while the user could barely hear the cue. The trace showed mixing was bypassed. A later build logged attenuation and restoration for 31 successful actions. These observations establish different stages. They do not establish the listening quality of another revision.

**Offline regression.** Replay start A, start B, repeated start A, end B. The first simulation reassigned the active serial to A and missed restoration. With duplicate starts filtered before assignment, B retains ownership and the original level returns once. Repeat with a manual change first observed on the duplicate. The new user value must survive.

Replay a failed action, interrupted playback, delayed completion after a restart, unavailable device, manual slider change, mismatched session and failed restoration. Check the expected command order and final ownership. Request synchronized clips and logs for timing plus the user's listening judgment for balance. Restore the previous controller and any separate static audio override together. Never use a successful callback count as proof of audible playback.
