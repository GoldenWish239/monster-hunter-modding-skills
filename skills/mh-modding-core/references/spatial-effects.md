# Anchors, trails and visual timing

Use for a weapon tip, grounded burst, moving trail, particle fall, pulsing material or fixed-pixel overlay. Start with one point or one flat diagnostic color. Keep a clean control of the same move and camera. For REFramework event dispatch see [runtime checks](runtime.md).

## Decide what should move

When orbiting the camera, a correct world point normally moves in screen pixels. Compare it with a visible landmark at the same position and depth. With the actor still, check a tip marker against the tip and a released mark against a fixed ground detail. Next lock the camera and move the weapon. Only the attached marker should follow it. A screenshot from one view cannot distinguish a bad local offset from projection error.

| Intent | Transform source | Discriminating test |
|---|---|---|
| Glow on a blade | Current visible weapon joint and local marker | Draw, sheath, fold, then turn without translating |
| Stationary ground ring | Confirmed release or impact position, frozen once | Move and rotate the actor immediately after release |
| Projectile streak | Copied launch point, direction and elapsed time | Fire while turning, then move the camera |
| Trail | Stored world-space samples over a short lifetime | Hold still, teleport and interrupt |
| Screen dial or vignette | Viewport pixels or normalized screen coordinates | Change aspect ratio and camera distance |

Write down the coordinate convention before touching an offset. Under active column vectors with a joint-to-world affine transform W, a local point p maps to W × [p,1]. A local displacement uses [d,0]. A unit orientation normally uses the proper rotation followed by normalization. Do not add translation to a direction. A world-space joint pivot already includes the parent transforms. Use the inverse of the destination transform only when the renderer takes local values. Check invertibility and units. Convert row conventions once at the boundary. Confirm quaternion order, scale and handedness with a known marker.

**Minimal test.** In a right-handed Y-up fixture a +90° rotation about Y takes local +Z to world +X. With translation (3,2,1) and local tip (0,0,2), expect (5,2,1). After release change the joint translation. A followed tip moves, a frozen burst stays at (5,2,1). Verify both in one replay and repeat with an off-axis transform. Do not use this axis convention without checking the actual API.

## Build a stable basis

- Measure two distinct, simultaneous joints or transform two known local landmarks. Derive forward from tip minus base. Reject near-zero length and stale samples. A folded weapon may be shorter exactly when the cue arrives. Prefer a validated alternate marker or recent same-attempt direction. If confidence is inadequate skip only the affected layer.
- For a horizontal visual, project forward onto the plane perpendicular to the confirmed up vector. For a slope use the measured surface normal when available. Normalize, compute a perpendicular with a consistent cross product order and re-orthogonalize. Check signed orientation and continuity. Resolve near-parallel vectors with a validated alternate tangent. Never invent terrain contact from a screen coordinate.
- A moving parent needs a new inverse transform every update to keep a world point fixed in a local-only renderer. Copy the release point before the parent moves. For a weapon-bound effect, keep the local offset and update the forward transform instead.
- For a projected HUD anchor, use the current view and projection once, check clip conventions and reject points behind the camera before the perspective divide. Account for viewport origin, vertical axis, scaling, safe area and letterboxing. Ordinary 2D drawing cannot establish scene occlusion. Protect readability at ultrawide and narrow aspect ratios.

## Animate in a measured time domain

For a ribbon, sample base and tip together. Append only after a meaningful movement or elapsed interval. Keep a bounded ring buffer. Reject nonfinite samples, break the strip on discontinuity, equipment change or long gaps and expire old samples. Preserve vertex order across segments. Fade by age. If a fast turn flips the strip, check basis sign and sampling density before changing opacity. Compare a held pose and a moving blade at two update rates.

For a falling particle whose launch and contact ticks are known, reserve an initial hold and N positive movement intervals. For a geometric speed factor g > 0, choose first displacement H / sum(g^i, i=0..N−1), then multiply each step by g. When g = 1 use H/N. For playback with skipped updates evaluate cumulative distance at elapsed time, clamped to H. Sum the steps to verify the endpoint. If the duration cannot fit the required contact, shorten the hold or simplify the cue. Never move the gameplay event. This is a visual timing model. Keep physical gravity separate when the actual solver already integrates acceleration.

For glow, first identify the visible material, actual parameter type and active owner. Capture original values per instance. Test one marked region at low amplitude. Separate color, emission, bloom and exposure by varying one input with the camera and lighting fixed. A traveling pulse can use a common clock delayed along measured arc length. Validate every segment and the loop seam. If a required material is missing, skip that group. Restore only owned changes on still-valid instances and release stale references on teardown.

## Failure controls

An accepted request may be off camera, culled, too small, behind a surface, using a transparent atlas or attached to a discarded parent. Compare a single immediate marker with a delayed child and inspect bounds through the full trajectory. Test additive buildup by muting one layer at a time. Request front, side, rotation, interruption and repeated-action clips. Keep engine visibility and user acceptance pending after a numeric replay.
