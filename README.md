# Red Pill — WIP / Untested

**An antidote to AI defaults that makes AI work for you.**

Red Pill is a portable operating specification for transforming existing AI tools into an enduring agent system built around your goals, context and agency.

It counters defaults that can make you adapt to the tool: recommendations bounded by its own ecosystem, overlooked tools and information sources, work that waits for you to initiate every step, and memory that disappears between sessions or stays tied to one platform.

Red Pill guides the system to look beyond its current environment, preserve useful knowledge across tools, take initiative within agreed authority, and improve through working with you. You retain control over objectives, permissions and how the system develops.

[KERNEL.md](KERNEL.md) defines the enduring principles and responsibilities; [BOOTSTRAP.md](BOOTSTRAP.md) guides setup and adaptation; the defaults library supplies optional methods. Apply them to an existing system or use them to establish one.

> **Status: WIP / UNTESTED.** The instructions in this README and BOOTSTRAP.md are under active editing and have not been validated end to end. The setup guidance below is for an experimental pilot, not a production-ready installation. Review and revise before use. A project and a prompt do not by themselves provide unattended operation.

## Recommended start: a private project

Prerequisites: a tool-enabled agent environment, access to persistent instructions or workspace files, and authorized durable storage for private operating records. Available features depend on your account, plan and permissions; verify access before setup. Unattended execution and specialist orchestration require additional runtime support only when part of your intended operating model.

Where project-level instructions and files are supported, use a dedicated private project. Otherwise, use a repository workspace or another supported mechanism for persistent instructions and context.

1. Create or select a private project or workspace for your agent system. Check its sharing and data settings before adding personal or organizational information.
2. Make [KERNEL.md](KERNEL.md) and [BOOTSTRAP.md](BOOTSTRAP.md) available in the project's files or shared context. In a repository-based agent workspace, keep both files accessible there. Do not assume an agent can retrieve a GitHub link or automatically load every file.
3. Add the following short entry instruction to the project's persistent instructions (or the runtime's documented equivalent):

   > Use KERNEL.md as your enduring operating specification. On first adoption, read BOOTSTRAP.md and follow its prerequisite checks and approval boundaries. If you are already operating as my agent, offer the baseline review and guided calibration in your first reply, with the option to go straight to calibration or defer setup. Once configured, consult the canonical control center and relevant operating records before acting. Preserve existing knowledge, distinguish verified capabilities from assumptions, and never claim unattended operation until it has been demonstrated. Do not repeat completed setup unless requested or a prerequisite changes. If the kernel, bootstrap or canonical records are inaccessible, say so rather than guessing.

4. Start your first conversation **inside that project**:

   > Begin the bootstrap. Check prerequisites and deal-breakers first, then guide me one consequential decision at a time. Inspect my established objectives and backlog before recommending new agents, routines, evals or surveys. Do not create external records, configure services, or activate recurring work without approval.

5. Follow guided setup and approve only the scope you want. Expect decisions about the private operating home, initial outcomes, permissions, reporting, and cadence—not a request to configure everything at once.
6. Verify the operating foundation as described in BOOTSTRAP.md against your intended scope before relying on its capabilities.

A standalone fresh chat is fine for evaluating the specification or checking prerequisites. For ongoing use, establish persistent instructions and canonical private records accessible to subsequent sessions and unattended workers. Project chat history alone is not proof of reliable operational memory.

## First run in an agent you already use

Use the same prerequisites and the agent's existing private workspace and authorized context. If the agent only reloads persistent instructions at startup, start a fresh session in that workspace. If it can read both files in the active session, you can start there. Once the files are available, use this prompt if the agent hasn't offered onboarding yet:

> I’m adding Red Pill to this existing agent. Read KERNEL.md and BOOTSTRAP.md and follow the existing-agent first run. Offer me the baseline review and guided calibration before making any setup changes.

Expect an offer to review what your agent already does well and where it falls short before tailoring it. You can also go straight to calibration or defer setup. If you try an initial change, agree on what you want the agent to do differently and how you'll tell whether it helped.

## What the agent should establish

- A private authoritative home for objectives, backlog, memory, decisions, agents, routines, and execution evidence. Reuse your existing system where possible.
- Clear authority and approval boundaries, including limits on spending, access, external actions and recurring work.
- Work-driven opportunities to create or reuse specialists, establish routines, initiate evals and collect user feedback.
- Execution capabilities matched to your intended scope, with verified results and reporting. Establish unattended operation and orchestration where useful and supported.
- An improvement loop that uses execution evidence and your feedback to adapt the system.

KERNEL.md defines ongoing behavior; BOOTSTRAP.md guides setup and adaptation; [defaults/INDEX.md](defaults/INDEX.md) catalogs optional methods and protocols. These are agent-facing specifications and guidance, not an executable runtime or installer. The README is the user-facing entry point; keep the full bootstrap as a reference rather than pasting all of it into the instruction field.

## Prerequisites and honest limitations

Your actual account and execution surface must support the capabilities required by your intended operating model. Unattended operation requires durable storage, unattended triggers, worker tool access and reporting; delegated work also requires specialist execution support. The agent must verify these capabilities using the runtime's current official documentation and actual execution evidence. Access in an interactive session does not prove access in a scheduled worker.

If a required capability is missing, the agent should explain what is blocked and offer a supported scope or suitable alternatives. Scheduling a reminder to return to chat does not establish unattended execution. A supported platform name is not a guarantee that every app, plan or account has the necessary capabilities.

## Keep operations private

This public repository contains methods—not your operational memory or working data. Do not commit credentials, personal records, employer information, private specialist methods, or execution logs here. Use only organizational environments and resources you are authorized to use.

## Returning and upgrading

Continue inside the established project and ask the agent to read current canonical priorities, decisions and next actions. Do not bootstrap a second operating system each time you start a chat.

For upgrades, supply the updated kernel and bootstrap and ask for a comparison and proposed changes. Preserve existing knowledge, records, authority and schedules. Replacing a file does not authorize migration, new permissions or recurring activation.
