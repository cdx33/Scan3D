# Scan3D · Start here

A native iPhone scanner for rooms, objects and exteriors. Scan3D is a working title. This is a plan and prompt kit. It contains no finished scanner, app licence or installed extensions.

## The first run

1. Unzip the kit into a fresh folder outside all existing projects. Open the folder containing AGENTS.md in Codex on the Mac. Keep it separate from Weft. The folder itself becomes the new app project. If Finder places Scan3D inside another folder, open the inner one.
2. Open Guide.html for the copy buttons, or use the numbered files in prompts. If a preview disables buttons, open the extracted guide in a browser or select the prompt text. The guide works locally.
3. In the Codex composer select GPT-6.3 Astra and Medium. If you see a Power slider, use Advanced. Enable Plan mode with the control or type /plan and press Return where supported. Paste the step 00 prompt below. You can do this before Xcode is ready.
4. Read the response. In the same chat, switch to GPT-6.2 Sol, Medium, Default for step 01, then paste only the next prompt. For a paired step, send Plan first, read it, then switch to Default and send Build for that same step. If there are two Build prompts, send them one at a time and inspect the tests in between. Avoid starting both automatic implementation and a second copy of Build. No global configuration edits are needed.
5. Start with steps 00–03. Make the demo easy to understand. Aim for a saved Basic room at 08. Use 09 to find problems before adding complexity. Steps 19–22 are optional experiments.

### First prompt · 00 · Plan on

```text
Read AGENTS.md and prompts/00.md in this folder. Carry out step 00 only in Plan mode. Make no changes. Give me the Mac readiness check, a Basic-first plan and the smallest useful room test. Explain any decision that needs my input in plain English.
```

## One-time Mac setup before an iOS build

The read-only check on 21 December 2026 found Xcode 26.6 in /Applications/Xcode.app, while the shell selected /Library/Developer/CommandLineTools. Xcode reported that its licence had not been accepted. Codex CLI was 0.154.0. Recheck on the machine you use.

- Open Xcode yourself. Review the licence and accept it if you agree. Finish first-run component setup, including a compatible iOS Simulator runtime.
- For command-line builds the following export applies only to that shell. Codex should set it in the same shell as each build if needed. No machine-wide change is required.
- In Xcode, connect your own test iPhone and select its signing team when a physical build is needed. App distribution is a separate decision.

```sh
xcode-select --print-path
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -version
xcodebuild -checkFirstLaunchStatus
xcrun --sdk iphoneos --show-sdk-version
xcrun simctl list devices available
```

If setup is incomplete, continue with the design and replay specifications. Treat builds as unverified. A simulator can test the replay interface. Actual camera tracking, sound, LiDAR and timing need physical hardware.

## Model and mode choices

| Use | Model | Effort | Mode |
|---|---|---|---|
| Architecture, geometry, registration, live AR and audits | GPT-6.3 Astra | Medium | Plan when indicated, Default for edits |
| Bounded SwiftUI work, storage, performance and integration | GPT-6.2 Sol | Medium | Default |
| Small copy-only or test-fixture corrections | GPT-6.2 Sol | Light if offered, otherwise Medium | Default |
| Failure diagnosis | GPT-6.3 Astra | Medium | Plan first for unknown causes |

Model availability varies. Prefer the desktop picker. In a CLI session use /model to inspect choices. If the named options are missing, use the strongest coding model shown for Astra steps and the balanced model shown for Sol steps, at Medium if offered. The installed CLI may show a different list from the desktop app. Use normal speed. Leave Ultra and Persistent off for these short, reviewable tasks. These are development choices. The scanner itself needs no OpenAI key, paid model tokens or network service.

## How to stay in control

- One numbered step at a time. A new chat is fine at a milestone. Read docs/Status.md first and transfer any unrecorded plan decisions. Use a fresh chat at 09 and 18 for a second look at the files.
- Plan means read-only. Default can change files. The two review steps can write their review and progress report only. No code is changed in those reviews.
- Before advancing, check the named automated evidence. Fix failed dependencies first. Independent work can continue while hardware checks remain pending. Do not count pending checks as passes.
- Put field measurements in docs/Field-runs.csv. Save photos and sensitive scans on the device. No uploads or release are part of these instructions.
- docs/UX.md adapts the relevant Design with Intent practices to this scanner. The optional setup in that file is for people who want the original external skills. The tasks work without installing them.
- The reference sheet in docs/Sources.md distinguishes Apple and OpenAI documentation, research precedents and our proposed targets.


## Milestones and stopping points

| Steps | Why this comes next | Continue when |
|---|---|---|
| 00–03 | Resolve setup and make camera guidance understandable in a replay | A person can follow a cue, skip a corner, recover and finish the demo |
| 04–09 | Prove the minimum useful room on the standard iPhone | A real room opens again with its scale, edits and visible gaps intact. Use 09 to separate fixes from missing evidence |
| 10–11 | Add LiDAR and compare results fairly | Basic still works, Auto gives a measurable benefit, and a slow scan can end with a useful draft |
| 12–14 | Check the hardest ordinary-phone reconstruction assumption | A real textured surface has independently checked scale. A folder of images or sparse points is an intermediate result |
| 15–18 | Add compatible Apple processing, an exterior, resumption and a beta review | Each enabled capability has its own evidence. Keep incomplete features unavailable or labelled as research |
| 19–22 | Explore echoes, lighting, local AI and external radio | Keep only experiments with repeatable benefit over a simpler option |

**Keep the first product small.** Treat 09 as the first major decision. If a regular iPhone produces a useful saved space, 10–11 can turn this into a room-only pilot. Defer objects and exteriors when the room still needs work. Never block an independent LiDAR investigation on an unfinished camera-only mesh. Preserve the ordinary-phone milestone as unfinished until there is evidence.

**To save Codex usage**, send only the prompt for the current checkpoint. When the extracted folder is open, you may refer to a numbered file instead of pasting the full text. For example, with Plan enabled, send “Read prompts/04.md. Run only its Plan prompt. No edits.” When ready in Default, send “Execute only the Build prompt in prompts/04.md using the plan we just reviewed.” When there are two builds, specify Build 1 or Build 2. The shorter message still requires Codex to read the referenced file. Use prompts/Help.md for a failed test, a fresh chat or an oversized step.

**Keep guidance local.** Camera motion and local geometry drive the first version. The next view must improve an important missing observation. Two unsuccessful requests for the same corner should lead to an alternative, manual entry or a partial finish. Check the time to save separately from any later processing. No paid AI call belongs in the live guidance loop.

## All steps

| Step | Objective | Model | Effort | Mode for each message |
|---|---|---|---|---|
| [00](prompts/00.md) | Check this Mac and agree the first milestone | GPT-6.3 Astra | Medium | Plan |
| [01](prompts/01.md) | Design the fastest useful room scan | GPT-6.2 Sol | Medium | Default |
| [02](prompts/02.md) | Create the native iPhone project | GPT-6.2 Sol | Medium | Default |
| [03](prompts/03.md) | Make the scanning flow usable without sensors | GPT-6.2 Sol | Medium | Default |
| [04](prompts/04.md) | Connect the camera and motion sensors | GPT-6.3 Astra | Medium | Plan → Default |
| [05](prompts/05.md) | Trace and measure a real room in Basic mode | GPT-6.3 Astra | Medium | Plan → Default |
| [06](prompts/06.md) | Choose the next useful viewpoint locally | GPT-6.3 Astra | Medium | Plan → Default |
| [07](prompts/07.md) | Guide movement, aim and capture in AR | GPT-6.3 Astra | Medium | Default |
| [08](prompts/08.md) | Save, edit and reopen a useful room | GPT-6.2 Sol | Medium | Default |
| [09](prompts/09.md) | Decide whether the Basic room flow works | GPT-6.3 Astra | Medium | Default · fresh chat |
| [10](prompts/10.md) | Add the LiDAR path on supported phones | GPT-6.3 Astra | Medium | Plan → Default |
| [11](prompts/11.md) | Tune speed and the decision to finish | GPT-6.2 Sol | Medium | Default |
| [12](prompts/12.md) | Scan an object with an adaptive outline | GPT-6.3 Astra | Medium | Plan → Default |
| [13](prompts/13.md) | Prove shape and scale without LiDAR | GPT-6.3 Astra | Medium | Plan → Default → Default |
| [14](prompts/14.md) | Turn real observations into a textured model | GPT-6.3 Astra | Medium | Plan → Default → Default |
| [15](prompts/15.md) | Use Apple Object Capture where available | GPT-6.2 Sol | Medium | Default |
| [16](prompts/16.md) | Reconstruct a visible exterior | GPT-6.3 Astra | Medium | Plan → Default → Default |
| [17](prompts/17.md) | Return later and improve one area | GPT-6.3 Astra | Medium | Plan → Default |
| [18](prompts/18.md) | Audit the full experience before a beta | GPT-6.3 Astra | Medium | Default · fresh chat |
| [19](prompts/19.md) | Test whether echoes actually help | GPT-6.3 Astra | Medium | Plan → Default |
| [20](prompts/20.md) | Test a separate lighting pass | GPT-6.3 Astra | Medium | Plan → Default |
| [21](prompts/21.md) | Benchmark local AI against simple rules | GPT-6.3 Astra | Medium | Plan → Default |
| [22](prompts/22.md) | Explore external radio sensing separately | GPT-6.2 Sol | Medium | Plan |

## Project references

- [Product decisions](docs/Product.md) and [UX requirements](docs/UX.md)
- [How to choose a view](docs/Guidance.md), [testing](docs/Testing.md) and [field sheet](docs/Field-runs.csv)
- [Current checkpoint](docs/Status.md), [help prompts](prompts/Help.md) and [source links](docs/Sources.md)
- [Local step guide](Guide.html) and [project instructions](AGENTS.md)

Step 01 creates the detailed flow. Step 02 adds the build runbook. The reviews come later. This starter folder deliberately contains no compiled target, generated evidence or access credentials.
