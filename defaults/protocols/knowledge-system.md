# Knowledge system

Establish the knowledge system before relying on recurring work. It holds the context a fresh worker needs to act, the feedback and evidence that show how the work went, and the decisions that should change future behavior. Use storage the user controls and can inspect, back up, restore and transfer to another harness.

## Prerequisites

Choose an authorized private store, an owner who can manage access and recover the records, and a read and write path for each participating session or worker. Reuse the user's existing knowledge system when it meets these needs. A private folder of Markdown files is enough to start. A managed store is also suitable if it supports a portable export that preserves the records, their relationships and relevant provenance. Verify the receiving harness can read that export. Use harness memory for convenient retrieval while maintaining the authoritative records in the agreed store.

## Keep the minimum useful records

Use one index that points to the authoritative records and states who can read or write each set. Reuse existing files, views or systems of record through references where appropriate. Start with one active objective and one workflow that will use the knowledge.

| Record | Minimum useful content |
|---|---|
| Objectives and working agreements | Current objectives, what success looks like, confirmed preferences, decisions, constraints and authority. |
| Work and operating state | Open commitments, owner and next action, last run and handoff, relevant environment and access, and links to the source records. |
| Feedback and observations | Dated user feedback, relevant corrections, scheduled run results and evaluation findings. Record the source and enough evidence to interpret each finding. |
| Learning and changes | The concern or opportunity, what was tried, what happened, what practice or decision changed, and when or how to check the effect. Include countermeasures here or link to the existing library. |

Use an agreed entry point, for example an `index.md` in the private workspace. Give the routine its location in the task configuration. Each harness can use its own retrieval mechanism to reach the same records. Preserve identifiers or stable links across export and import. Use the [knowledge hygiene protocol](context-and-knowledge-hygiene.md) to reconcile stale or conflicting records.

## Capture, act and learn

1. Capture useful feedback at its source, whether it comes from a survey reply, an ordinary correction, scheduler history, a tool probe or an evaluation. Retain a short finding and a private evidence reference, with its source, date and a stable identifier. Distinguish the user's stated preference, an observed result and an agent inference. Keep consequential inferences provisional until confirmed.
2. At the next relevant run, retrieve current objectives, authority and open findings. Consolidate duplicates, choose a worthwhile action within scope, and record what was done or what decision is needed. Use the same finding or source identifier on a retry. Where multiple workers can write, use the store's conflict-safe update mechanism or assign a single writer to shared records.
3. Verify the result and record what improved, stayed unresolved, or should be tried next. Update the authoritative decision, preference or workflow only when supported by evidence and authority. Link it back to the finding and verify that later work applies it. Keep the weekly survey informed by the result and its follow-up.

Retain only what is useful and permitted. Use references and short summaries for private source material and keep credentials out of the records. Keep records and access separate where personal and work contexts require it. If the store is unavailable, report the blocked read or write through the approved channel. Defer actions that depend on missing context or a durable update until the store is reachable.

## Verify persistence and portability

- In the intended worker, read the index and a relevant current record through the normal path. Write a harmless, authorized observation and verify a later run retrieves it and uses it in a relevant decision. Check both read and write access in the actual unattended context.
- Open the same records from a second approved harness or an independent reader. If a transfer is needed, test the export in a separate location and check that a current objective, an open item and a feedback-to-change link survive. Record which access and transfer paths were exercised. Leave cross-harness execution unverified when only an export or independent read was tested.
- Check that a survey reply and an automated observation each enter the store with their source intact. Verify that at least one leads to a later action or explicit decision and a recorded result. See the [scheduler and transfer evaluation](../../evals/README.md#evaluate-scheduled-work-and-interactive-transfer).
