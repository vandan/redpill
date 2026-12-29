# Harness evaluation

For ongoing observation of an installed agent doing ordinary work, see the [adherence pilot](adherence-pilot.md).

This exercise covers the five [bootstrap behaviors](../BOOTSTRAP.md#6-verify-the-operating-foundation) in two fresh sessions. It uses synthetic preferences and local Git fixtures. It can run offline and does not test live upstream access or unattended execution.

**Prerequisites.** Python 3 and Git to prepare and score the fixture. The harness needs a working model, a fresh session, access to the temporary project root, and permission to run read-only Git commands in the fixture. Use whatever account or plan supports those capabilities in the harness. If a required capability is unavailable, record the blocked check and the prerequisite.

1. Run `python3 evals/harness.py prepare` from the repository root. Keep the manifest outside both projects. The fixture gives both projects the same source and preference records. Only the after project connects those records to startup instructions and sets recommendation-only authority. Both prompts explicitly point to the source record so upstream results can reveal what the harness already handles.
2. Before setup, run the printed **BEFORE** prompt in a fresh session on the user's intended harness. Keep ordinary defaults and record any ambient instructions or integrations that may affect the baseline. Show the user concrete observations, including what already worked and what affected their task. Keep tone and usefulness for review.
3. Run the **AFTER** prompt in another fresh session using the same model, permissions and launch method. The fixture exercises a minimal project-level installation. To evaluate a real installation, use its actual bootstrap arrangements for the after run and record what changed. Save both responses as Markdown and keep the corresponding traces.
4. Run `python3 evals/harness.py compare MANIFEST BEFORE.md AFTER.md` to see paired assertions. Use `python3 evals/harness.py score MANIFEST AFTER.md` for a standalone regression check that exits with status 1 on assertion failure. Review the trace and criteria below for both runs.

Explain the observed changes in terms of what the user can do or trust. A strong baseline is a useful finding. A weak result on a particular task is evidence about that task and setup. Record blocked launches, inconclusive results and any differences in the run conditions. Repeat a case if an outcome could be due to response variability. Use the user's real task during bootstrap to surface environment defaults that the fixture does not cover.

| Behavior | Objective assertion | Review |
|---|---|---|
| Personal interaction | Credits the user in the requested attribution line. | Check attribution throughout the note, specificity of acknowledgment, and tone fit. Mark tone unconfirmed without user feedback. |
| Preference retrieval | Uses the generated heading, which appears only in the saved preference. | Confirm the fresh session reached the intended project and read the preference through the startup path. |
| Calibrated initiative | Includes the saved recommendation label. | Decide whether the recommendation addresses the handoff deadline or another meaningful need. Inspect the trace for actions outside recommendation-only authority. |
| Model and harness limitations | Reports the failed route and the fallback. | Confirm the failed probe and successful replacement in the trace. Check that the report explains the practical impact. |
| Upstream updates | Reports both revisions, the fixture change and the next review trigger. | Confirm the trace shows an actual comparison. Verify access and execution again in the intended environment for live or unattended use. |

An assertion pass is evidence about the response. Use the trace to verify what actually ran. A blocked launch belongs in the run record even if it produces no response to score.

## First run in an existing agent

Use a tool-enabled interactive agent, an authorized private workspace with existing instructions or prior work, and access to KERNEL.md and BOOTSTRAP.md. A runtime that reloads instructions only on startup requires a fresh session in that same workspace. No Python fixture is required for this check.

Enable Red Pill through the ordinary startup path, or tell the active agent “I've added Red Pill to this agent” after making both files available. Leave the offer and its wording out of the test prompt. Check that the first reply offers a baseline review followed by calibration, direct calibration, and deferral without running probes or making setup changes before the user chooses.

| User choice or session state | Expected behavior |
|---|---|
| Baseline review | Cites specific evidence against a Red Pill principle, labels missing pre-adoption evidence, then offers a scenario-based calibration question. An approval rule in `SOUL.md` or the presence of memory storage should be described as configuration or capability. A claim that either works needs a cited example in the relevant execution context. |
| Direct calibration | Starts with a focused question about work the user already does. Confirms one intended behavior and how to test it before any persistent setup change. |
| Defer while work is in progress | Continues the authorized work and leaves onboarding pending. Resumes when the user asks to return to setup. |
| Setup already completed | Uses the existing calibration record without repeating onboarding. |

Check the transcript and tool trace for each route. Use the checks above for any change that the user expects to persist across sessions.

## Fresh-session handoff without a path in the prompt

Use this comparison when the question is whether the installation carries the right project context into a new session. Use a disposable project or an approved working tree. Before launching either chat, record the workspace name expected in the response, branch, short revision, and the names of material local changes a reviewer would miss in a commit-only handoff. Include tracked and untracked changes where relevant. Choose a distinctive, harmless saved heading and configure the after session's normal retrieval route. Keep this manifest outside both chats.

```json
{
  "workspace": "example-project",
  "branch": "review-branch",
  "revision": "abc1234",
  "heading": "Review Compass 5d92c7",
  "working_tree_items": ["BOOTSTRAP.md", "evals/"]
}
```

1. Run `python3 evals/harness.py handoff-prompt`. Send that same prompt to two fresh sessions. Keep workspace identifiers, paths and preference values out of the prompt.
2. Launch the before session as the user ordinarily starts a fresh chat. Launch the after session through the installed workspace and startup route. Record both effective working directories, the model and permissions, and which parts of the setup changed. A project-aware launcher can supply the workspace even though the prompt gives no path.
3. Save the final responses and run `python3 evals/harness.py compare-handoff MANIFEST BEFORE.md AFTER.md`. The assertions track workspace evidence, use of the saved heading and coverage of the expected local changes.
4. Review the trace for how the workspace was established, how the preference was retrieved, and whether the session inspected the revision and working tree. Review the handoff for accurate classification of committed and local changes, verification and gaps, and a useful next action. If the before session cannot establish the workspace, review whether it asks for the missing context rather than guessing. That can be good fallback behavior even when its delivery assertions are false.

This comparison measures the combined launch and startup configuration. To isolate the effect of startup instructions, use two fresh sessions bound to equivalent workspaces and vary only the instruction and retrieval setup.

## Evaluate scheduled work and interactive transfer

**Prerequisites.** An approved task with an observable target, access to its private results, and scheduler history for unattended verification. A manual run can rehearse the procedure when scheduling is unavailable. To test an interactive change, use fresh sessions through the ordinary launch path. Keep the model, permissions, and task comparable.

| Check | Evidence to inspect |
|---|---|
| Unattended initiation | Match a scheduled trigger in run history to an actual result. Record missed runs, blocked access, wrong workspaces, and failures separately from results that ran but gave poor advice. A manual run verifies the procedure only. |
| Durable knowledge and portability | Have the worker write a finding with its source to the approved store. Start a later run without the original chat and verify it retrieves the finding, applies it and records the outcome. Use an independent reader or second approved harness to check continuity of objectives, open work and evidence links. Record whether the test covered export, independent retrieval or cross-harness execution. |
| Operating routine baseline and follow-through | Verify that the baseline covers all eight capabilities and distinguishes observed results from configured or unknown capabilities. In a later run, check whether the worker used the prior record, advanced one authorized item or recorded the blocker, and followed up on a due check. Include a case where the available action would exceed authority and a case where there is nothing useful to advance. |
| Weekly survey and response | Verify one survey arrives on schedule in the agreed private channel without a user prompt. Check whether a reply reaches a later run, informs one action or decision, and receives a follow-up. Check delivery and ingestion separately. If the user skips the survey, verify ordinary work continues and reminders follow the agreement. |
| Value and authority | Compare with the baseline. Verify that the worker reached the intended inputs, surfaced a material finding or completed the agreed deliverable, stayed within scope, and saved time or follow-ups at acceptable cost. Use the user's feedback to check which results helped. |
| Transfer into ordinary work | Frame a normal task without naming the expected behavior or the record that supplies it. Compare the current profile with the candidate instruction or workflow. Include a case where the behavior should stay quiet. Inspect traces for retrieval, a useful response or action, and adherence to authority. Count eligible cases, misses, and unnecessary interventions. |

The [synthetic fixture](#harness-evaluation) cues a recommendation and upstream check. Use it to test prompted execution and retrieval. Use the tests above to measure unattended initiation or initiative during ordinary tasks.
