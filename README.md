# Red Pill

**An antidote to AI defaults that makes AI work for you.**

Red Pill helps you adapt an AI agent around your goals, working preferences and authority. It helps surface defaults that matter, such as tools favoring their own ecosystem, fresh sessions losing project context, or an agent waiting for direction when you wanted it to take initiative.

Start with a guided review of your current setup or go straight to tailoring. Red Pill is an experimental set of operating instructions for an agent you already use. The project has exercised individual checks in Codex. Setup still needs verification in your own environment.

## Objectives

Red Pill aims to change how your AI behaves out of the box.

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

Once you’ve tried a guided review or started tailoring and want Red Pill to carry into future sessions, continue in the same chat:

> Help me keep using Red Pill here. First ask where I want it to apply and what I want to carry into a fresh session, unless we already established both. Check only the workspace and existing instruction or preference locations relevant to that scope. Propose the smallest setup, explain how we’ll verify it in a fresh session, and wait for my approval before saving anything.

The agent should check what your account and permissions support before recommending a setup. Depending on the environment, it might reuse a private project, a repository with project instructions, or another authorized place for context and preferences. If the chat is outside the intended workspace, it should help you choose where to continue. Changes that apply across projects need your explicit choice. If the current environment supports only chat, continue there and have the agent explain what can carry into a future session.

You can begin in a project or profile you already use. Once both files are available, tell the agent you are adding Red Pill and ask it to follow the [existing-agent first run](BOOTSTRAP.md#first-run-in-an-existing-agent). For future adoption through persistent instructions, include that first-run direction in the agent's startup instructions. If the runtime only loads those instructions at startup, use a fresh session in the intended workspace.

### Check that it works in a fresh session

During setup, agree on one harmless preference you can spot in a response, such as a distinctive heading for review handoffs. Start another fresh session using the agreed launch path and ask for a handoff or another relevant task without restating the preference or giving a project path. Check that the agent identifies the intended workspace, applies the preference and uses the relevant current records. If it misses, check the launch location, startup instructions and record access before relying on continuity.

Use [bootstrap verification](BOOTSTRAP.md#6-verify-the-operating-foundation) for the full checks and the [harness eval](evals/README.md) for a repeatable before-and-after comparison. Verify scheduled or delegated work in the environment where it will run.

## Keep working and update when useful

Use the agreed launch path and ask the agent to resume from your current priorities and decisions. Review relevant upstream changes against the version you use, and agree on what to adopt before changing your setup.

To monitor how an existing profile applies Red Pill during ordinary work, use the [persistent adherence pilot](evals/adherence-pilot.md#run-the-pilot-from-persistent-profile-instructions).

This public repository contains the operating specification and optional methods. Keep personal records, credentials, employer information and private execution logs in your authorized private workspace.
