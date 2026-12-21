# Guidance logic · Local rules first

Choose the next helpful observation, then stop. This is a design to validate. Tune it with measured outcomes. No per-frame language-model calls or image uploads.

## Data to keep

For each candidate wall, opening or object patch, record identifier, observed bounds, origin, supporting keyframes, distinct viewing directions, sharpness, stable tracking, occlusion flag, optional depth quality, scale source, last improvement, attempts and whether skipped. Do not assume the number of unseen surfaces is known.

Maintain a separate “what remains” list for the active objective. A closed outline matters for a room. A hidden back can remain missing for a partial object. An unseen roof is outside a façade scan. A shot of optional texture cannot create a new mandatory task.

## Example decision procedure

```text
If permission or tracking fails, preserve the draft and show recovery.
Reject blurred frames and near-duplicates as geometry evidence.
Update only the surfaces visible from each accepted viewpoint.
If all required evidence exists, offer Finish and optional improvements.
If the user ends early, save a partial model with its missing regions.
Generate a small set of local views or a stationary alternative.
Reject moves the user skipped and positions with no clear basis.
Rank visible missing structure above optional detail.
If worthwhile, hold one cue until it succeeds, becomes invalid or expires.
If progress stalls, offer a manual correction or Finish with gaps.
```

For the first experiment, compare candidates within the same priority tier using the following illustrative score. Each input is scaled to 0–1. Each weight is a tuning value. The result may fall below zero and has no probabilistic meaning.

```text
score = 0.50 × expected new coverage
      + 0.30 × improvement in viewing angle
      + 0.20 × expected image quality
      − 0.20 × movement burden
      − 0.25 × repeat penalty
```

Exclude unsafe or unknown movement options before scoring. A high score never overrides this rule. Observe occlusion from the estimated scene. If a viewpoint cannot be evaluated, prefer a small device movement or manual action. Break ties in favour of less movement, then stable ID. Show only one prompt. The interface must not oscillate on small sensor noise.

## Worked acceptance cases

| Case | Inputs in formula order | Expected |
|---|---|---|
| Doorway edge | 0.8, 0.7, 0.9, 0.3, 0 | 0.73 |
| Duplicate doorway | 0.1, 0.1, 0.9, 0.2, 1 | −0.03 |
| Detailed bookshelf with uncertain route | Any | Excluded before scoring |
| Same-centre panorama | New directions, negligible translation | Counts towards visibility only |
| Full plan, covered area behind sofa unknown | Required boundaries confirmed | Finish available. Furniture detail is optional |
| Two unsuccessful prompts on one corner | No new evidence | Offer an alternate view, manual entry or partial finish |
| Tracking drops mid-capture | A stale cue arrives later | Drop the stale event and keep the last good draft |

## Prototype defaults

- Start the decision loop around 3 times per second, independent from camera rendering. Recalculate after substantial movement or useful input. Profile this rate on older phones.
- Start with two unsuccessful attempts per patch and a no-progress check after 10 seconds of active tracking. Pause these timers while the user reads, rests or handles an interruption.
- Use a broad zone that allows small positioning differences. Lock cues briefly, allow instant skip and remove them on loss of tracking. A prompt should move the phone only as far as useful.
- Move from first-frame silhouette to a projected target only after perspective or depth supports it. A change of shape can come from camera position, orientation or a moving subject. Do not assume a silhouette match proves a 3D measurement.
- Classify “ready for the selected goal”, “partial”, “needs scale” and “cannot verify” separately. Make progress descriptive, for example “3 of 4 marked corners checked”. Omit the denominator if it is unknown.
