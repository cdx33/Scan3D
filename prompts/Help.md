# If you get stuck

Use one prompt at a time. Paste the failing command or a specific decision after the prompt only when Codex cannot inspect it in the project. Leave out credentials, identifiable photos and private room details.

## Return in a new chat · GPT-6.2 Sol · Medium · Plan

```text
Read AGENTS.md and docs/Status.md. Inspect current changes and the last numbered prompt's checks. Summarise what works, what has evidence, outstanding phone trials and the next unfinished checkpoint. Give me the next prompt ID, mode and effort. Do not change any files.
```

## A check failed · GPT-6.3 Astra · Medium · Plan

```text
Read AGENTS.md, the current step and latest relevant test output. Find the first concrete failure, separate setup issues from code errors and explain the smallest way to reproduce it. Give the likely cause, smallest safe fix and one regression check. No edits or silent installations. If this is a device-only issue, say exactly what evidence is missing.
```

## Fix the diagnosed problem · GPT-6.2 Sol · Medium · Default

Use Astra Medium for tracking, reconstruction, data loss or alignment failures.

```text
Apply only the agreed correction in the current step. Preserve other changes and add a regression test for the failure. Run the failing check first, then relevant tests from docs/Runbook.md if available. Preserve the quality criteria and expected values. Record the actual result and any remaining MANUAL check in docs/Status.md. Stop here.
```

## The step is too large · GPT-6.3 Astra · Medium · Plan

```text
Keep the current goal and its acceptance criteria intact. Split the unfinished part of this step into two or three small, independently testable increments. For each give one paste-ready Default-mode prompt with a boundary, a fixture, a check and a clear stop condition. Identify dependencies and leave all files unchanged.
```

## Review a high-risk change · GPT-6.3 Astra · Medium · Plan · Fresh chat

```text
Read AGENTS.md, the selected prompt, docs/Status.md, the changed files and the supporting tests. Review the implementation against the intended experience. Prioritise silent data loss, unsafe prompts, missing fallbacks, inaccurate units, pose mistakes, accessibility and misleading completion. Provide evidence and a reproduction for each finding, plus missing tests. Make no edits.
```

## Revise interface wording · GPT-6.2 Sol · Light if available · Default

```text
Use docs/UX.md. Change only the selected cue and affected accessibility text. Prefer one familiar verb and one action. Keep timing, sensor logic and completion criteria unchanged. Check compact layouts and large text and list any MANUAL checks. Update status and stop.
```
