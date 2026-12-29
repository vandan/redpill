# Red Pill

**An antidote to AI defaults that makes AI work for you.**

Red Pill helps you adapt an AI agent around your goals, working preferences and authority. It helps surface defaults that matter, such as tools favoring their own ecosystem, fresh sessions losing project context, or an agent waiting for direction when you wanted it to take initiative.

Red Pill is an experimental operating specification for an agent you already use. Start with a guided review or go straight to tailoring. For ongoing use, establish a **portable knowledge system** in storage you control. The scheduled operating routine uses it to advance your objectives, and the weekly survey adds your feedback to what the system learns from its own work.

## Objectives

Red Pill aims to improve what your AI does during ordinary work and what it can accomplish between sessions.

- **Counter provider bias.** When your AI defaults to its own provider’s models or tools, have it consider alternatives and compare them on results, cost and the access you authorize.
- **Look beyond the sources already connected.** When built-in search or existing integrations return stale or incomplete information, have your AI identify better sources and check what it can access.
- **Reduce dependence on prompts.** When your AI would wait for another instruction, have it flag opportunities, identify blockers and advance useful work within the authority you’ve granted.
- **Keep context across sessions and tools.** When a new chat or platform switch would make you start over, pick up from decisions, routines and unfinished work stored in records you control.
- **Turn repeated work into capabilities.** When your AI rebuilds the same report or repeats a corrected mistake, have it turn proven methods and corrections into reusable workflows and checks.
- **Define success on your terms.** When the AI treats more output as progress, have it measure what you actually wanted, such as reclaiming evenings for your family.
- **Carry personalization principles into a new environment.** When a work AI starts with its own defaults, give it a head start with principles you’ve refined in your personal setup, such as how to communicate, when to take initiative and when to ask. Choose the principles that fit and adapt them to the new environment’s goals, policies and permissions.

## Try it in one chat

**Prerequisite.** An AI session that can open public links or read files you attach or paste. Availability depends on your tool and account. Red Pill requires no installer, terminal or connector.

Paste this into a new session:

> Read KERNEL.md and BOOTSTRAP.md from https://github.com/vandan/redpill. Confirm you can read both. Then ask whether I want a guided baseline review followed by tailoring, want to go straight to tailoring, or want to defer setup and continue my current work. You can read the public Red Pill files. Keep the first pass in chat and ask before changing settings, saving persistent instructions or making external changes.

If your agent cannot open the repository, attach or paste [KERNEL.md](KERNEL.md) and [BOOTSTRAP.md](BOOTSTRAP.md) into the same session.

The guided review uses safe checks your environment supports to show what already works, what gets in your way and what Red Pill could change. It distinguishes demonstrated behavior from configuration and unknowns. The tailoring route asks focused questions about your goals and how you want the agent to handle real situations. Either route can use a small real task to show what changes.

## If you want to keep using Red Pill

**Prerequisites.** Choose an authorized private store that you can inspect and transfer across harnesses. For unattended operation, you also need an account and workspace with scheduling enabled, authority to create the task, and a worker that can reach the relevant knowledge records and approved result destination. If scheduling is unavailable or declined, use the same records in an existing review or on demand. The [scheduled operation guide](defaults/protocols/scheduled-operation.md#prerequisites) covers execution options for Codex and Claude Code.

Once you have identified a recurring problem or objective, continue in the same chat:

> Help me pilot Red Pill for one profile or workspace. Read the knowledge system, scheduled operation, and user feedback guides. Start by finding a private, portable place for the knowledge this pilot will use and create. Reuse an appropriate store I already have if possible. Use an objective we’ve identified to draft the operating routine and weekly survey, and explain how you’ll verify that feedback reaches the store and changes later work. Wait for my approval before saving or scheduling anything.

The [knowledge system guide](defaults/protocols/knowledge-system.md) covers the records to keep, how to reuse an existing store, and how to test continuity. The [operating routine](defaults/protocols/scheduled-operation.md#what-to-schedule) uses those records across all eight kernel capabilities. The [weekly survey](defaults/protocols/user-feedback.md#weekly-user-survey) adds your feedback. Red Pill follows up on one priority and records whether the change helped.

### Check that it works in a fresh session

If you adopt project instructions or expect fresh sessions to pick up a routine's output, agree on one observable effect, such as applying a saved handoff preference or retrieving an unresolved finding. Start a fresh session through the normal launch path and ask for an ordinary relevant task without identifying the expected behavior or its file. Check that the session finds the intended context and uses it appropriately.

Use [bootstrap verification](BOOTSTRAP.md#6-verify-the-operating-foundation) for the full checks and the [harness eval](evals/README.md) for a repeatable before-and-after comparison. Verify scheduled or delegated work in the environment where it will run.

## Keep working and update when useful

Review the routine's results against your objective and adjust, pause or retire it as evidence warrants. Keep useful findings in records you control. Review relevant upstream changes against the version you use, and agree on what to adopt before changing your setup.

To monitor how an existing profile applies Red Pill during ordinary work, use the [persistent adherence pilot](evals/adherence-pilot.md#run-the-pilot-from-persistent-profile-instructions).

This public repository contains the operating specification and optional methods. Keep personal records, credentials, employer information and private execution logs in your authorized private workspace.
