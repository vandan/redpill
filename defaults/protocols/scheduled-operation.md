# Scheduled operation

Start with the **Red Pill operating routine** for one profile or workspace. It advances the user's objectives and develops the agent system that supports them. Use a real objective to prioritize actions and judge value. Review all eight kernel capabilities over the cycle and establish the weekly user survey at setup.

## Prerequisites

Set up the [portable knowledge system](knowledge-system.md) first. Use an account and workspace that allow scheduled work, an authorized worker that can read and update the relevant knowledge records and reach the private delivery destination, and permission to run at the chosen cadence and cost. Reuse an existing scheduler where it meets those requirements. If the feature is unavailable, disabled, or declined, use the same task and records on demand or in an existing review.

| Execution environment | What to check before choosing it |
|---|---|
| Codex on desktop | Confirm Scheduled is available for the signed-in account and workspace. For a local project, the computer and app must be running and the project available. Choose the project directory or a Git worktree based on which files the worker needs. A web task can use authorized uploaded context or connected tools when enabled, with no direct access to your local folder. [OpenAI scheduled tasks documentation](https://learn.chatgpt.com/docs/automations?surface=app) |
| Claude Code on desktop | Confirm desktop task support and access to the target folder and tools. Local scheduled tasks require Claude Desktop 1.1.5368 or later and run while the app is open and the machine is awake. [Claude Code desktop scheduled tasks documentation](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| Claude Code in the cloud | Confirm an eligible Pro, Max, Ultra, Team or Enterprise account. On managed accounts, check the organization setting and any required role permission. Provide the inputs through an authorized repository or connection accessible to the worker. [Claude Code cloud scheduled tasks documentation](https://code.claude.com/docs/en/routines) |

## What to schedule

Run the operating routine on weekdays by default. Run weekly and monthly checks when due. Deliver the survey on the user’s agreed weekly schedule, with its own trigger if needed for timing or delivery. Reuse existing routines that cover the same work. Adjust cadence to workload, cost and urgency.

| When | Work |
|---|---|
| First run | Establish a baseline for all eight capabilities. Identify the effective worker, workspace, kernel revision, records, model, tools, sources, permissions and delivery path. Verify essential access with read-only probes. Record what is configured, authorized and demonstrated. Note gaps, the current objective and one useful initial action. |
| Every run | Read the current priorities, authority, open commitments, prior results and new feedback through the knowledge index. Check for overdue or failed tasks, stale handoffs, blockers and material changes. Verify critical access when needed. Complete or advance one valuable action within scope, or record the decision that blocks it. Write the result and useful automated observations back to the knowledge system. |
| Weekly | Reconcile work and delegated results. Sample ordinary sessions as well as scheduled runs for missed opportunities or repeated corrections. Update durable learning and test one relevant countermeasure if warranted. Compare progress with the user's objective. Deliver the [weekly user survey](user-feedback.md#weekly-user-survey) on the agreed schedule and report follow-through on prior feedback. |
| Monthly | Reassess all eight capabilities against the agreed maturity goals. Review environment drift, available tools and sources, and relevant upstream Red Pill changes. Use the results and weekly survey replies to retain, adjust or retire routines. |
| After material change or failure | Recheck affected capabilities at the next run or sooner if the user needs the result. Check changes in model, harness, workspace, instructions, credentials, connectors, permissions or schedules. Record which behavior worked again and which remains blocked. |

### Coverage across the kernel

| Core capability | Scheduled responsibility | Evidence to keep |
|---|---|---|
| Context and continuity | Verify access to the current priorities, preferences, decisions and handoffs. Reconcile stale records and periodically test retrieval from a fresh session or worker. | Record and revision reached, and one example where retrieved context was applied. |
| Objectives and prioritization | Compare open work with the user's current objectives. Choose the most valuable available next action and surface trade-offs that require the user's decision. | Objective, selected action and progress against the agreed outcome. |
| Work management and execution | Find stalled or overdue commitments. Advance, unblock or reconcile approved work and verify completed outcomes before closing it. | Work item, action taken, result and remaining blocker or owner. |
| Information access | Check whether critical tools and sources are reachable and current. Probe approved alternatives when a coverage gap affects work. | Probe result, source freshness or coverage, and any access gap. |
| Proactive and autonomous operation | Review run history for missed, failed or duplicative jobs. Initiate the most valuable authorized action without waiting for another prompt. | Scheduled trigger, resulting action or reason none was warranted, and verified output. |
| Delegation and orchestration | Reconcile delegated work against its assignment. Verify returned results and their handoff. Delegate a bounded task when authorized and when a specialist or parallel work materially helps. | Assignment, result and verification, or the outstanding prerequisite. |
| Learning and systematization | Turn a recurring correction or proven method into a durable preference, workflow or countermeasure. Recheck it on later work. | Before-and-after example and the location of the retained practice. |
| Evaluation and system improvement | Compare observed behavior with expectations and user feedback. Test one targeted change and track its effect on outcomes, intervention burden or cost. | Baseline, observed effect, user feedback when available, and keep, revise or retire decision. |

Reuse the [calibration record](../templates/calibration-record.md) or the user's existing records. On the baseline and monthly review, mark each capability demonstrated, limited, unverified or outside the agreed scope, with brief evidence and the next check where useful. A covered capability can be manual or limited by design.

## Run one pilot

1. Choose the profile or workspace and one current objective that will guide the job's priorities. Capture a recent example of friction and agree on what improvement would look like.
2. Agree on the schedule and review date, the worker and workspace, the source and revision of the kernel, the minimum inputs, the allowed actions and costs, and where results should go. Set the survey day, private channel and reply path at the same time. Start with read-only probes and authority to update the approved private operating record. List any additional reversible actions the user authorizes, such as updating an agreed handoff or resuming a known-safe internal task. Ask before changing schedules, governing instructions, configurations, permissions, spending or external commitments.
3. With the user's approval, rehearse the task in the intended execution context and check the actual reads, probes and result destination. Verify the first unattended run and first survey delivery from scheduler history and actual output. After a reply, verify that a subsequent run can use it. When the job is blocked, record the missing prerequisite in the approved result location if reachable. Otherwise check the scheduler's run history from the review. See [evaluation criteria](../../evals/README.md#evaluate-scheduled-work-and-interactive-transfer).
4. At the review date, use evidence from the run and the user's feedback to keep, revise or pause the routine. Split work into another schedule only when a different cadence, worker, or authority boundary would help.

### Starter task

Save the following task with the agreed details filled in and a copy of, or a verified path to, the schedule and coverage tables above.

> Run the Red Pill operating routine for [profile, workspace and execution context] in support of [current objective]. Use [kernel and operating guides at the agreed revision] and begin at [private knowledge index]. Read and update only [approved records]. Work within [allowed actions and cost]. Deliver results to [private destination] and surface decisions only through [approved review channel].
>
> On the first run, establish the environment and capability baseline. On later runs, check the last result, run history, priorities and open work. Follow the schedule and coverage tables, using review dates in the operating record to determine which checks are due. Recheck affected capabilities when a change or failure is evident.
>
> Choose one useful action you can take within scope and verify the result. Where a recurring gap warrants a test, consult [countermeasure record]. If an action requires more authority, record what decision is needed and continue with any useful work already authorized.
>
> Deliver the user survey on [weekly schedule] via [approved private survey channel] if this job owns delivery. Read replies through [approved reply path]. Pick one improvement from the feedback, act within scope or surface the decision needed, and report what happened at the next survey or sooner when useful.
>
> Record the trigger and run date, action and evidence, blocked or unverified checks, and the next review or decision. Carry open findings forward without duplicating them. Keep quiet runs in the private record.

Keep the first pilot review outside the job itself. Check scheduler history there so a job that never fires or cannot deliver is visible.

## Maintain a small countermeasure library

Use an existing private capability or decision record. For each entry, record the failure and its observable trigger, affected objective, candidate method, required access and cost, test and outcome, and adoption status. Mark an option as verified only in the environments where it has worked. For example, when built-in search misses recent primary sources, compare the current search against the X API or the `last30days` skill if authorized and relevant. Evaluate `codex-plugin-cc` where it addresses a specific workflow or harness gap. Treat these names as candidates until a comparison establishes their value.

If a routine repeatedly demonstrates a useful behavior that needs to occur during ordinary work, test the smallest relevant project instruction or reusable workflow. Compare fresh sessions on the same ordinary task, including a case where the behavior would add noise. Retain the change when it helps within the agreed authority. A routine can keep delivering value on its own while this is being evaluated.
