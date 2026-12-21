# Scan3D · Project rules

This folder is the root of a new, standalone iPhone project. It is intentionally independent of Weft. The working title and iOS 17 baseline are provisional. Prefer native Swift, SwiftUI, ARKit, RealityKit, Vision and capability-gated RoomPlan. Keep pure geometry independent of camera APIs. Never copy unrelated code or settings.

## Each turn

- Read this file, docs/Status.md and the named prompt. Read only the product, UX, testing or guidance sections relevant to this task. If a required artifact was created in an earlier step, inspect it. Do not read all prompts to implement one step.
- Verify the working directory. Inspect git status and current diffs if a repository exists. Respect uncommitted work. Do not initialise Git automatically, commit, push, publish, deploy, sign on someone’s behalf or change global settings. Do not install tools or spend money silently.
- Plan-only prompts return a plan with no file edits. Wait for the corresponding Default-mode request before making changes. Resolve routine engineering choices yourself. When a product decision genuinely conflicts with the brief, identify it and ask one focused question.
- Implement just the selected scope. Prefer a small, working vertical slice and deterministic tests. Never change a threshold, expected result or a real hardware failure to make a check look green.
- Establish the actual Xcode scheme and available destinations. When needed set DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer on the command only. Never accept legal terms or bypass first-launch checks. Use docs/Runbook.md after step 02. No invented test results.
- On write steps update docs/Status.md with completed work, unresolved decisions, exact validation, outstanding device checks and next step. Keep the file short. For reviews, limit edits to the review and status. Keep raw images, microphone data, private room coordinates, tokens, signing material and local builds out of version control.

## Product rules

- Keep Room, Object and Exterior available on the Basic path as they are implemented. On capable devices Auto may use LiDAR. Always offer camera-only operation. Check API availability individually. Never require an account, paid inference or microphone permission for the core experience.
- Capture must have a visible exit. Show one cue at a time. Restore useful work after failure. Accept partial results with honest labels. No invented surfaces, precision, coverage, progress or safe walking routes.
- Separate measured, estimated, user-entered and unknown geometry. Persist metres, source and transforms. Scale must be independently checkable. Unseen geometry cannot silently become measured.
- Use local rules for coverage, camera angles, ranking and stopping. If optional local inference fails, retain a usable fallback. Sound and special lighting are separate opt-in studies.
- The UX contract is docs/UX.md. The original Intent resources are optional. Apply only the parts relevant to the named task. Avoid loading all skills. Do not invoke external agents, upload inputs or install anything automatically.

## Return at the end

Summarise in plain English what now works, what changed, checks run with real results, remaining limits and the next numbered prompt. Mark human checks MANUAL. If blocked, include the first actual error, the smallest remedy and independent work completed. Never continue into the next numbered step by default.
