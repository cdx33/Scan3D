# UX brief · Help someone finish a scan

The user is holding a phone, moving through a real space and dividing their attention. Give one useful direction at a time. Keep the camera visible, the next action reachable and a way out at every point.

## One journey

| State | What appears | Useful alternative |
|---|---|---|
| Start | New scan, recent projects, clear local storage status | Open a saved scan without camera access |
| Choose | Room, Object or Exterior with one-line examples | Remember the last choice, keep change easy |
| Prepare | Ask for camera access only when needed. Explain what will stay on the phone | Manual plan, existing scan or replay in development |
| Establish | Tap the object or find the floor. Show the visible selection | Adjust the box, draw manually or retry |
| Move | One nearby position zone or a small lateral movement cue | Stay here, Skip, choose another angle |
| Aim | Show the outline or brackets only when orientation matters | Manual shutter, alternate accessible cue |
| Capture | A brief checkmark or optional haptic on a useful view | Undo and pause |
| Review | Required gaps before optional refinements, with honest scale status | Finish with gaps or improve selected area |
| Reopen | Saved date, dimensions, uncertainty and selected patch | Restore prior revision or keep separate |

### Two alternatives to compare

**A · Position then aim.** Use a broad floor marker when a floor and useful reachable position are established. When the person arrives, replace it with an outline of the proposed view. Reduce to framing brackets when the shape is uncertain. A single photo supplies a silhouette only.

**B · Stay in place.** Highlight the missing region or name it, suggest a slight change of phone position and accept manual input. This may be better in a narrow room, from a seated position or when there is no reliable floor. Offer it without asking for medical information.

Default to A only where it makes sense. Never demand an exact phone pose. Choose B when the person cannot or does not want to move. Compare task success, blind spots, repeated prompts and comfort.

## Native iPhone screen anatomy

1. Top safe area. Compact capture goal, tracking issue if relevant and an accessible close or pause control. Expose camera-only override through the capture settings.
2. Viewfinder. One target. Use a solid outline for observed geometry and a dashed target for the prospective view. Pattern, icon and text convey the state without colour. Contrasting labels need a backing surface against bright and dark scenes.
3. Lower safe area. One short action sentence, then reachable controls. Finish stays within reach. Skip or another view is always available. Avoid competing labels, animated banners and repeated alerts.
4. Review. Start with the saved result. Show unresolved issues like “Door width needs a check”. Let a tap reopen only the relevant area. A skipped patch stays visible in subsequent revisions.

## Words and responses

| Situation | Suggested cue | Response |
|---|---|---|
| Need a different viewpoint | “Move the phone a little to the right.” | Wait for displacement. A wrist turn alone does not count |
| Phone in position | “Keep the cabinet inside the outline.” | Capture once if steady and sharp |
| Blank wall | “Include the corner or door frame.” | Offer manual corner selection |
| Tracking lost | “Point at the last area you scanned.” | Show a saved reference if available. Timeout to review |
| Inaccessible patch | “This corner is still hidden.” | Skip or enter a measurement |
| Glass or reflective surface | “Check this opening.” | Let the user confirm window, mirror or opening |
| Enough for the current goal | “Room outline ready.” | Finish or add detail |
| Missing height | “Add a height to see the room in 3D.” | Save the flat plan now |
| Failed alignment | “We couldn’t match these scans.” | Keep both, try another common feature |
| Storage pressure | “There’s little space left.” | Save current work and defer extra detail |

## Accessibility and safety requirements

- Use system components, Dynamic Type, generous hit areas of at least 44 × 44 pt for primary controls, meaningful focus order, VoiceOver and accessible custom actions. Test compact widths, large sizes and long translated strings.
- Pair sound and haptics with visible feedback. Announce meaningful state changes once. Never read a live progress stream aloud. Respect reduced motion, contrast, differentiate-without-colour and transparency preferences. No fine alignment or timed gestures as the only path.
- Keep Skip, Pause, Finish and a stationary alternative reachable. Never instruct walking backwards, entering traffic, approaching a drop, stepping over furniture or looking at the screen while traversing an uncertain route. Do not imply obstacle detection.
- Preserve the last good draft when access changes or the app is interrupted. Keep camera use obvious. Sound is off until requested, with permission at use and an immediate stop. No surprise flash. The main flow works without either.

## A concrete replay to test in step 03

| When | Visible instruction | What the app accepts |
|---|---|---|
| Floor found | “Mark the first corner.” | Tap or use the accessible centre target |
| Three corners confirmed and one is blocked | “Can you see the last corner?” | Look from here, mark manually, Skip or Finish |
| The person chooses another view | “Move the phone slightly right.” | A useful sideways shift. Ignore rotation alone |
| The edge is now visible | “Line up the corner.” | A steady view and a confirmed point |
| Nothing improved after two attempts | “This corner is hidden.” | Enter a measurement or save an unfinished plan |
| User chooses Finish | “3 corners confirmed. One unchecked.” | Save and reopen with the missing corner preserved |

A replay describes a **known four-corner test scene**. Never assume all rooms have four corners. Keep the controls in the same place through these transitions. Test whether a novice can explain each uncertainty and find Finish without help.

## Applying Design with Intent

The following practices are adapted to this scanner from [Design with Intent](https://designwithintent.ai/skills/) and [Apple’s AR guidance](https://developer.apple.com/design/human-interface-guidelines/augmented-reality).

| Focus | Use in this project |
|---|---|
| journey and wireframe | Compare the two approaches above and map interrupted scans before styling |
| articulate | Make each cue a short, testable action without sensor jargon |
| fortify | Specify the draft and next action after losing tracking, access or storage |
| include | Design a stationary, screen-reader and reduced-motion path from the start |
| evaluate and measure | Observe a novice, record actual outcomes and flag unsupported precision |
| specify | Hand off each state with entry, exit, input, retained data and tests |

**Optional original resources.** The supplied project works without a third-party installation. For the full collection, review [the author’s installation page](https://designwithintent.ai/#install) and [the repository](https://github.com/ghaida/intent). Its published command is shown below for reference only. It installs the full collection. Review the source, destination, clients and prompts before choosing to install anything. The skills installer documents its own telemetry. Keep app scans separate.

```sh
npx skills add ghaida/intent --all
```

Use only the relevant guidance per task. In Codex CLI, use the skill picker or a dollar-prefixed skill name if installed, for example `$journey` or `$include`. The website’s slash labels are names in this guide. They are separate from the built-in /plan command. No original third-party skill, scripts or model settings have been installed by this kit.
