# Verification and evidence

Use one source of truth per assertion. A passing test, successful build, simulated scene and human phone trial are four different pieces of evidence. Never turn a missing device check into a pass.

## What to test and where

| Test level | Examples | What it establishes |
|---|---|---|
| Pure Swift | Units, coordinates, known polygons, ranking, stops, scale, merge and undo | Mathematical and state invariants |
| Replay and UI | Permission denied, blur, tracking lost, skip, save, relaunch, cancellation | Repeatable flow and recovery |
| Physical phone | Room scale, alignment, depth quality, audio routing, exposure, battery and thermals | Behaviour of the tested device and scene |
| Human evaluation | Comfort, learning, one-handed use, VoiceOver, focus, safety and trust | Whether the product helps actual people |

## First walkthrough

1. Choose a modest room. With permission, measure a reference wall and at least one different wall and opening independently. Keep the check distances out of calibration and editing until after the trial.
2. Put the phone in aeroplane mode. Start a Basic room scan. Record active capture, time to first useful plan, time to a saved model, later processing and required corrections separately. Use one row in Field-runs.csv per independent check, repeating the same trial ID for multiple lengths. Count a trial only once for timings or failures. Include a row even if no length could be obtained. Leave unavailable measurements blank. Use neutral scene IDs.
3. Close the loop, confirm height, review a partially hidden corner, save, terminate, reopen and check reported units. Correct a corner and undo. Verify a partial finish has a truthful label and can be resumed.
4. Repeat in a furnished room with a blank wall and a blocked corner. Introduce one interruption. Test a glass door open and closed in separate trials.
5. Repeat on a non-LiDAR iPhone and a LiDAR phone. On the Pro run both forced Basic and Auto on the same scene. For a fair comparison alternate order across trials. Forced Basic on a Pro cannot replace testing a regular phone.
6. Repeat with another person who did not design the flow. Ask them to reach a saved result without coaching, describe what remains uncertain and correct one dimension. Record hesitation, false cues and any time they feel unsafe, with their consent.

## Initial product targets for a simple room

These are proposed capture budgets. Measured performance is still unknown. Save a useful partial result when a budget is exceeded. Do not count processing time as free.

| Objective | Camera-only capture | LiDAR-assisted capture | Finish criteria |
|---|---|---|---|
| Quick | 30–60 seconds | 15–30 seconds | Closed or explicitly partial outline, scale status and saved draft |
| Standard | 1–3 minutes | 30–90 seconds | Reviewable boundaries and main openings, checked height or explicit missing height |
| Detailed | 3–6 minutes | 2–4 minutes | Selected extra surfaces, with a visible exit at every stage |

For the first product decision, prioritise Standard. A saved usable plan in three minutes on Basic or ninety seconds on Auto is the pilot goal. Report time-to-save separately from camera time. If it misses, identify the longest delay or lowest-value cue before adding more sensors.

## Comparison rules

- Log failures as well as successes. Report sample size and failed or partial attempts by device and scene. With very few samples list individual errors. Do not interpret a tiny pilot as a population result.
- For each independent check, absolute error is |estimate − reference|. For positive lengths report 100 × absolute error / reference. Use metres in the sheet. Measure errors on the original estimate and keep post-edit values separate.
- Record the median and 90th percentile once there are enough observations. Also report worst errors, rejected scans, prompt count, repeated cues, manual corrections and time. Never report “accuracy” based only on the number of surfaces found.
- Investigate any unflagged error exceeding the larger of 5 cm or 2% of a held-out wall length. Use this to flag problems in the pilot only. Tighten or revise only with an explicit rationale before the next trial.
- Any silent data loss, invented measurement, unsafe movement instruction, unconsented recording or inaccessible exit blocks the relevant feature. An untested path remains pending.
- For objects, compare calliper or ruler measurements on a textured box and a curved object, missing faces and export consistency. For exteriors use one accessible façade, two independent lengths and a repeated-window case. Never require an unsafe vantage point.
- Track device heat, dropped frames, memory, queue limits, capture set size and time after Finish. Check network activity separately from aeroplane-mode success. Ordinary scanning must make no external inference request.
- Optional experiments use the same inputs with and without the extra signal. Test against a simpler control and reserve new scenes for evaluation. Include the time spent getting the extra input.

## Manual release checklist

- [ ] Test Basic on a standard phone and on a Pro with depth disabled.
- [ ] Test Auto on compatible hardware and unsupported combinations via replay.
- [ ] Complete, abandon, interrupt, recover, delete, undo and export each supported goal.
- [ ] Test VoiceOver, accessibility text sizes, increased contrast, reduced motion, different lighting and seated use.
- [ ] Verify expected permission prompts. No mic prompt in the core path. No automatic upload of scan data.
- [ ] Check real exported dimensions and orientation in a separate viewer.
- [ ] Record what failed, what has no evidence and which features should remain unavailable.
