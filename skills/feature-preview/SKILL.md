---
name: feature-preview
description: Preview existing changes on demand, or show a feature as it is built. Use when someone wants to know what changed, where to try it, or how to verify it.
---

# Feature Preview

Give the person commissioning the feature an early turn at the controls. Use their language and the names they see in the product. Show what changed, why it matters, and how to tell whether it works.

## Preview existing work by default

A bare invocation or a request to show existing work means **inspect and demonstrate**. Stay in this mode through the checkpoint. Only enter the build workflow below when the user explicitly requests implementation. Preserve source, index, fixtures, and user data during inspection.

1. Honor a named feature, commit, or range first. Otherwise start with `git status --short` and inspect relevant staged, unstaged, and untracked source changes. Ignore unrelated noise and secret files. If the worktree has no user-facing change, inspect a short recent history for the latest demonstrable behavior. Label its commit or working-tree scope. Outside Git, use a named artifact or the current task context. If there is no identifiable target, ask for a feature or reference.
2. Pick one behavior the user can recognize. Follow its real route, UI label, or CLI entry point. Check prerequisites such as the role and sample input. Use a running local instance when available. If it is offline, give the project's documented launch and replay steps. Avoid seeding, deploying, or triggering real external actions to produce a preview.
3. Lead with a clickable destination or copyable command, then give one action and its expected result. Say exactly what was observed and what was inferred from source or tests. A redirect to login verifies the gate only. If the rest needs a signed-in session, say so. Finish after the checkpoint.

## Build a result they can try

1. Translate the request into one observable action and outcome. For a multi-part feature, name the first usable slice and what comes later. Pick a path that goes from input to real output. For a tiny change, go straight to the result and a quick check.
2. Implement that slice through the normal entry point. Reuse the project's launch command, preview surface, and development fixtures. Keep any demo data disposable. Respect the user's choice to review before further edits when requested.
3. Run the change. Identify a reachable target in the user's environment. Open the real page or simulator when available, perform the action, and observe the result. For backend work, exercise the actual command or endpoint. Confirm the destination, role, and sample input before labeling a preview ready. Keep a local preview available for the user when the host allows it.
4. Share the first working slice while larger work continues. Update again when the user can try a new behavior, a decision changes their experience, or a blocker affects the preview. Use one compact progress note across sessions when needed.

## Choose the shortest path to the change

| Change | Give the user |
| --- | --- |
| Web or mobile UI | A working link, or simulator and screen name, plus an action and visible result. Include the test role if it matters. |
| API or CLI | A repeatable request or command with safe sample input and the response field, output, or exit status to inspect. Use an environment variable for any credential. |
| Export, calculation, background job | A tiny input with a known answer and the actual artifact, changed record, or completed job result to inspect. |
| Refactor with unchanged behavior | An existing user journey or fixture that exercises the changed path and reproduces the expected behavior. |

A cloud worker's localhost may be unreachable from the user's device. Use the host's private preview when available. Otherwise give the exact local launch and replay steps, their prerequisites, and the checks you actually ran. If an account, browser, simulator, or service is missing, mark that layer **unverified**. Identify any mock or screenshot and explain what remains to be tried on the running feature. Use local or private preview surfaces by default.

## Write the checkpoint

Lead with where to try it. Adapt these labels to the user's language and omit empty rows.

- **Try it** — destination and up to three actions, with one concrete expected outcome.
- **How it works** — one sentence tracing the user's input through the changed rule to the output. Mention a file or technical term only if it helps the user find or understand that decision.
- **Checked** — observed result, input, and method. Separate an automated check from a browser interaction. Include one meaningful edge case when it matters.
- **Still open** — remaining behavior, blocker, or product decision. Continue agreed work unless the user requested a pause or the decision affects the outcome.

Example with fictional test data: “Choose Garden Villa and 4 May in the occupancy report. You should see 75% because three of four rooms were occupied. I checked the calculation with those four sample rooms. The mobile layout still needs a device check.”
