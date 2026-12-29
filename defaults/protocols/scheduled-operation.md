# Scheduled operation

Start with one recurring job that serves a current objective and can produce something the user can inspect. For example, review whether a recurring research workflow is missing timely sources, compare an authorized alternative when it is, and report only material results. The scheduler initiates the job. The saved task defines what the worker should do, what it can access, and when to stop.

## Prerequisites

Use an account and workspace that allow scheduled work, an authorized worker that can reach the inputs and private result destination, and permission to run at the chosen cadence and cost. Reuse an existing scheduler where it meets those requirements. If the feature is unavailable, disabled, or declined, use the same task on demand or in an existing review.

| Execution environment | What to check before choosing it |
|---|---|
| Codex on desktop | Confirm Scheduled is available for the signed-in account and workspace. For a local project, the computer and app must be running and the project available. Choose the project directory or a Git worktree based on which files the worker needs. A web task can use authorized uploaded context or connected tools when enabled, with no direct access to your local folder. [OpenAI scheduled tasks documentation](https://learn.chatgpt.com/docs/automations?surface=app) |
| Claude Code on desktop | Confirm desktop task support and access to the target folder and tools. Local scheduled tasks require Claude Desktop 1.1.5368 or later and run while the app is open and the machine is awake. [Claude Code desktop scheduled tasks documentation](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| Claude Code in the cloud | Confirm an eligible Pro, Max, Ultra, Team or Enterprise account. On managed accounts, check the organization setting and any required role permission. Provide the inputs through an authorized repository or connection accessible to the worker. [Claude Code cloud scheduled tasks documentation](https://code.claude.com/docs/en/routines) |

## Run one pilot

1. Choose an objective and a recurring decision or deliverable. Capture a recent example of what happened before the pilot and what would count as an improvement. A manual baseline is sufficient when there is no comparable earlier run.
2. Agree on the schedule and review date, the worker and workspace, the source and revision of the kernel, the minimum inputs, the allowed actions and costs, and where results should go. Start with read-only probes and recommendations, with writes limited to the approved private result record. Use the task prompt below or narrow it to the chosen objective.
3. With the user's approval, rehearse the task in the intended execution context and check the actual reads, probes and result destination. Verify the first unattended run from scheduler history and the delivered result. When the job is blocked, record the missing prerequisite in the approved result location if reachable. Otherwise check the scheduler's run history from the review. See [evaluation criteria](../../evals/README.md#evaluate-scheduled-work-and-interactive-transfer).
4. At the review date, use evidence from the run and the user's feedback to keep, revise or pause the routine. Split work into another schedule only when a different cadence, worker, or authority boundary would help.

### Starter task

Use one weekly review as an initial cadence if it fits the objective. Recheck environment access on the first run, after a known change or failure, and periodically for capabilities that can drift. Collect user feedback at the agreed review instead of asking the same questions on every run.

> Work toward [objective] in [workspace and execution context]. Use [kernel location and revision], [approved inputs] and [previous results]. Work within [permitted actions and cost]. Write your result only to [private destination]. If an input is missing, report which check was blocked and what would resolve it. Ask for a decision through the agreed review before expanding access, changing instructions, or making external changes.
>
> On the first run and when an affected capability is due for review or has changed, assess the tools, access and configuration needed for this objective. Record what is configured, authorized and verified in this worker. Use read-only probes and compare with the prior result where available.
>
> Sample recent work for missed opportunities, avoidable steering, and effective practices. If you find a recurring gap, check [countermeasure record] for a relevant option. When authorized, compare one candidate against the current approach on a representative task. Retain evidence and propose the smallest change that would help.
>
> At [feedback review date or cadence], use available feedback and ask only for what is missing. Where did the system help? Where did you still have to steer it? Which gap should we address first? Record the user's response when available.
>
> Record the run date, checked inputs, result, blocked checks, and any decision needed. Keep routine results in the private record. Surface material changes or decisions through [approved review channel]. If there is no material finding, leave a short run record.

## Maintain a small countermeasure library

Use an existing private capability or decision record. For each entry, record the failure and its observable trigger, affected objective, candidate method, required access and cost, test and outcome, and adoption status. Mark an option as verified only in the environments where it has worked. For example, when built-in search misses recent primary sources, compare the current search against the X API or the `last30days` skill if authorized and relevant. Evaluate `codex-plugin-cc` where it addresses a specific workflow or harness gap. Treat these names as candidates until a comparison establishes their value.

If a routine repeatedly demonstrates a useful behavior that needs to occur during ordinary work, test the smallest relevant project instruction or reusable workflow. Compare fresh sessions on the same ordinary task, including a case where the behavior would add noise. Retain the change when it helps within the agreed authority. A routine can keep delivering value on its own while this is being evaluated.
