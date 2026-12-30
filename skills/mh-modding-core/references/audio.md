# Authorized audio · from a source clip to a tested cue

Use for editing a supplied recording, adapting a permitted sound effect or diagnosing playback. Confirm the source, permission to transform it, intended game and trigger, protected sounds, and whether redistribution is permitted. Use only audio the user has supplied or authorized for this use. Keep extracted media, banks, third-party encoders and private recordings out of shared deliverables. For offline testing without a source use an original nonmusical click or noise burst.

## Choose the layer

- **Replacement.** If the existing event already matches the desired scope and timing, follow the event to the actual media. Trace all other consumers, including failure, ordinary attack, impact, movement and alternate equipment. A new waveform keeps the original event's triggers and stop behavior.
- **Additional cue.** If a narrower condition is required and a suitable supported runtime interface exists, test a local cosmetic cue with explicit identity and cancellation. See [event checks](runtime.md). Do not suppress a shared stock sound to simulate an exclusive replacement.
- **Mix change.** First adjust the new clip in an offline comparison. Reducing a game session can also reduce speech and unrelated effects. Require explicit user agreement for that behavior. Simulate a mixer in memory for tests. Never change the computer's master level or mute state to validate an effect.

## Record the input and target contracts

Inspect the file contents before trusting the extension. Record container, codec, byte size, sample rate, channel count and layout, sample representation, number of sample frames, peak, silence, loop points and source hash. One sample frame contains one value per channel. A PCM byte count divided by channels and bytes per sample yields the frame count. For compressed assets use a compatible decoder and inspect padding and delay separately.

For PCM WAV, a standard library can inspect supported formats. For broader inputs check [FFmpeg and ffprobe](https://ffmpeg.org/) capabilities. A local example is `ffprobe -v error -show_streams -show_format -of json input.wav`. For Wwise media check [vgmstream](https://github.com/vgmstream/vgmstream) for the actual stream and subsong. Decoder support does not establish encoding support. If the needed encoder is unavailable, deliver the verified intermediate and state exactly which native conversion is pending.

## Edit a copy and bound the audible window

1. Define cut points in source sample frames. Document whether the end is exclusive. Compute time as frame index divided by sample rate. Do not confuse game animation frames, audio sample frames or update callbacks. Derive the timeline from the measured animation rate and playback speed.
2. For a static non-looping cue, compare the decoded duration with the earliest applicable Stop, cancel, replacement or scene release. Use the event's own time origin. At constant animation speed, T = (end frame − start frame) / (nominal FPS × speed). If playback pitch stays fixed and samples start at zero with timestamps strictly before T, count min(source frames, ceil(T × sample rate)). Use exact fractions near integer boundaries. Confirm any different engine rounding rule. Check actual fades, loop release, pitch, latency and truncation separately. A negative or unmatched span needs investigation.
3. Check the onset after leading silence. Preserve the requested transient. Move a cut to a suitable boundary or add a short measured fade when permitted. Check loops for a jump in value or slope. Avoid an audible click when stopping mid-wave. Keep one unprocessed copy for level-matched comparison.
4. Convert once at high precision. Use a proper resampler for rate changes. For mono inspect channel polarity and energy first. An equal L/R average can cancel opposite-phase material. Check each channel and the fold-down before deciding on a matrix. Never silently discard a critical channel. Match requested mono, stereo or multichannel semantics.
5. Measure peak and average level, headroom, clipped runs, DC offset and overlap with other cues. A linear gain of g changes amplitude by 20 log10(g) dB for g > 0. Set the target from a comparable sound or explicit request. Sample peak alone cannot predict perceived loudness or guarantee true-peak headroom. Quantize only after processing and use appropriate dither when reducing bit depth.

## Verify the actual output

Reopen the delivered file or decode the intended media entry from the completed container. Compare rate, layout, frame count, peak, onset and duration. Compare samples exactly for a lossless operation where applicable. For a lossy codec align delay before checking waveform similarity, gain, silence and artifacts. Correlation can remain high after a severe gain error. Verify nearby unchanged media by digest and check the event paths again.

Run a small event replay with ordinary, success, failure, interrupt, overlapping owners, repeated input, stop, unequip and scene reset. Verify exact output IDs, active handles and pending tails. For a loop, require a positive stop path and bounded tail. Distinguish file decode, command dispatch, mixer readback and actual audibility. Request user listening at a consistent comfortable level with surrounding game sounds present. On failure restore the prior media, mappings and local playback settings as a unit.
