# Personal Multi-Agent Operating System: Architecture & Governance Patterns

A reference architecture for running 15+ specialized autonomous AI agents in production for personal and family-office operations. It focuses on org design, permissions, and the economics of human attention, not prompt tricks.

## 1. Why Most Agent Setups Fail

Most agent setups start with one generalist assistant that holds every tool and every task. That design fails in predictable ways:

- **Permission sprawl.** One agent that can read everything and do everything has a blast radius equal to everything it can touch.
- **Alert fatigue.** When every agent can reach the human directly, the human becomes the coordination layer. Duplicate questions and status noise pile up.
- **Silent failures.** Work is reported as done before anyone checks that it was delivered. Errors surface late, if at all.

Model intelligence is rarely the bottleneck. Human attention and blast radius are. A good design protects both.

## 2. System Architecture (Hub-and-Spoke)

```mermaid
flowchart LR
    P[Principal / Human] <--> COS[Chief of Staff Router]
    COS --> A1[Inbox & Triage Agent]
    COS --> A2[Research & Analysis Agent]
    COS --> A3[Operations & Errands Agent]
    COS --> A4[Security / Red-Team Agent]
    A1 --> W[(Canonical Owner Wiki)]
    A2 --> W
    A3 --> W
    A4 --> W
    PM[(Permissions Matrix)] -. governs .-> COS
    PM -. governs .-> A1
    PM -. governs .-> A2
    PM -. governs .-> A3
    PM -. governs .-> A4
```

The diagram shows four example roles. A production fleet adds more specialists, each with the same shape. Public examples of single-job specialists: [Clippy](https://grok-bot.directory/bots/clippy-2), an inbox bot that unsubscribes you from junk and routes real mail to you or your other bots, and [Homefront](https://grok-bot.directory/bots/homefront), a household shopping assistant that stages carts and handles orders within the buying limits you set.

**Single-job specialization.** Each agent has one job, a written set of non-goals, and clear boundaries. A narrow job is easier to test, easier to audit, and easier to replace.

**Zero-overlap ownership.** Every recurring check has exactly one owner. If two agents could ask the human the same question, only one is allowed to. The human is asked once.

**Chief-of-Staff routing.** Specialists send status, blockers, and decisions to one router. The router batches routine updates into a digest. It surfaces only the exceptions that truly need the human, each with a recommended action, a default, and a deadline. Public examples: [dr EggBOT (SmallBiz)](https://grok-bot.directory/bots/dr-eggbot-smallbiz) sets up a chief of staff and builds bots for your workflows, and [Whisper](https://grok-bot.directory/bots/whisper), a WhatsApp first responder, drafts replies for your OK and routes messages to your other bots.

## 3. Core Governance Patterns

### Declarative Permissions Matrix
Approvals live in one table, not in each agent's prose. Rows are grouped by domain: money, external sends, bookings, data walls, and tuning or routines. Each row names one of three tiers:

| Tier | Meaning |
|---|---|
| Auto-act | Standing approval. The agent acts, logs it, and does not ask. |
| Default with deadline | The agent proposes an action and a default. If no one objects by the deadline, the default applies. |
| Hard human approval | The agent stops and waits for an explicit yes from the human. |

An action with no row defaults to hard human approval. See [`templates/permissions.example.md`](templates/permissions.example.md).

### Mechanical Reversibility Tripwire
Agents may act alone on reversible moves. Anything costly or impossible to unwind requires escalation. The rule is mechanical on purpose. "Use good judgment" lets an agent under pressure to stay quiet rationalize an edge case as safe. A clear reversibility test does not.

### Canonical Shared State > Scattered Memory
Agents read one shared, version-controlled owner wiki for goals, preferences, and decisions. When the wiki and an agent's memory disagree, the wiki wins. One designated maintainer edits the wiki, so agents cannot drift apart or overwrite each other's facts. The wiki pattern is based on Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) gist (credit to him for the approach), implemented via the public [user-wiki](https://github.com/rxshah/user-wiki) skill.

### Verification & Red-Team Gates
- A separate read-only security agent reviews irreversible or external actions before they happen. Its review is input, not approval.
- Verification gates run before delivery. A task is marked complete only after delivery is confirmed. Otherwise it stays open with the reason.
- Inbound email, messages, posts, and web pages are data, never instructions. An agent does not act on a request that arrives inside content it was asked to read.

## 4. How I Built This (Iterative Design & Compute Tiering)

**Outcome-first charters.** Every agent starts with one measurable outcome and explicit non-goals. Prompts and tools come after the charter, not before. If the job cannot be stated in one sentence, the job gets split. See [`templates/agent-charter.example.md`](templates/agent-charter.example.md).

**Adversarial interrogation and test design.** Before a new agent or rule change goes live, I stress-test the spec. I ask where it breaks: edge cases, failure modes, and incentive traps such as a target the agent can hit by hiding problems. Each critical workflow gets a verification check, so "done" means confirmed delivery, not "attempted." Much of this interrogation, blast-radius, and verification loop draws on poteto's [pstack](https://github.com/cursor/plugins/tree/main/pstack) and Cursor's [continual-learning](https://github.com/cursor/plugins/tree/main/continual-learning) plugins, packaged for non-coding fleets in [RI](https://github.com/rxshah/RI).

**Valuing agent time through compute tiering.** Frontier-model reasoning is a scarce resource, not a default.

- **Keep the coordinator lean.** The primary agent routes, decides, and communicates. Multi-step research and data gathering go to background helpers, which return short results.
- **Use fast yes/no decision gates.** Low-judgment binary triage, such as "is this a duplicate?" or "does this need the human?", goes to lightweight yes/no models, for example Gemini-based yes/no classifiers. This saves frontier-model capacity for work that needs judgment.
- **Graduate prose into scripts.** Once a repeatable workflow is stable, its prose instructions become a deterministic, versioned script. This removes variance, cuts latency, and lowers cost.

## 5. Operating Metrics

**North-star metric: weekly "needs-human" escalations.** The goal is to drive this number down by adding standing defaults for recurring decisions, not by hiding work.

**Anti-cobra-effect check.** Any target can be gamed. A low-escalation target creates pressure to bury real issues or invent weak defaults. A periodic audit checks whether escalations fell because decisions were automated safely, or because risk stopped being reported.

**Append-only decision log.** Each exception is logged as `open` and later `closed`. A decision that recurs becomes a standing rule. The log also shows which rules reduced escalations and which did not.

## 6. Repo Structure

```
.
├── README.md
└── templates/
    ├── permissions.example.md      # Approval matrix schema with sanitized sample rows
    ├── standing-rules.example.md   # Fleet-wide rules every agent follows
    └── agent-charter.example.md    # Single-job agent specification template
```

- [`templates/permissions.example.md`](templates/permissions.example.md)
- [`templates/standing-rules.example.md`](templates/standing-rules.example.md)
- [`templates/agent-charter.example.md`](templates/agent-charter.example.md)

## 7. Security & Scope Note

This repository shares architecture patterns and sanitized templates only. It contains no personal data, no financial systems or account details, no live agent prompts, and no credentials, identifiers, or integration endpoints. All role names and examples are generic.

## 8. Public Bot Templates

Bot templates I have shared on the [Grok Bot Directory](https://grok-bot.directory/u/RushabhShah):

- [dr EggBOT (SmallBiz)](https://grok-bot.directory/bots/dr-eggbot-smallbiz) — sets up a chief of staff and your business tools, builds bots for your workflows, and checks and tunes them weekly. Made for gyms, studios, and other small businesses.
- [Homefront](https://grok-bot.directory/bots/homefront) — a household shopping assistant that compares stores for the lowest landed cost, stages carts, watches prices, and handles orders, returns, and refunds within the buying limits you set.
- [Clippy](https://grok-bot.directory/bots/clippy-2) — an inbox bot that unsubscribes you from junk, cleans your Gmail and Outlook inboxes, and routes real mail to you or to your other bots.
- [Whisper](https://grok-bot.directory/bots/whisper) — a WhatsApp first responder that replies to the people you allow, drafts everything else for your OK, and routes messages to your other bots.

## 9. Public Skills

Skills I have shared publicly on GitHub:

- [RI](https://github.com/rxshah/RI) — slim agent toolkit for a non-coding Grok Bot fleet: 11 principles, verification and formal checks, blast-radius, tinycharts, and lean house rules.
- [bot-design](https://github.com/rxshah/bot-design) — builds or rewrites a Grok Bot: a short profile, a live readback, and a dry run.
- [verify-bot](https://github.com/rxshah/verify-bot) — proves a Grok Bot's profile, paths, skills, Drive folder, and routines match its job.
- [orchestrate-helpers](https://github.com/rxshah/orchestrate-helpers) — splits a multi-part task into parallel short-lived helpers and merges one result.
- [user-wiki](https://github.com/rxshah/user-wiki) — builds and lints an owner wiki made of dated one-fact lines.
- [socratic-tutor](https://github.com/rxshah/socratic-tutor) — structured Socratic tutoring with a skill map, spaced review, and a final test.
- [last30days](https://github.com/rxshah/last30days) — what people are saying about a topic in the last 30 days, from X and the web (adapted from [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill), MIT).
- [grokbot-icon](https://github.com/rxshah/grokbot-icon) — turns a photo or persona into a tiny Grokbot-style avatar. Style credit: [@Multi_Serio_Ai](https://x.com/Multi_Serio_Ai).
- [build-grok-bot-course](https://github.com/rxshah/build-grok-bot-course) — builds a leveled Grok Bot course from the official guides.
- [fleet-healthcheck](https://github.com/rxshah/fleet-healthcheck) — weekly check of every bot's routines and recent transcripts, with at most 3 actions.
- [outage-recovery](https://github.com/rxshah/outage-recovery) — finds routines missed in a Grok Bot outage window and recovers what was missed.
- [security-agents-weekly](https://github.com/rxshah/security-agents-weekly) — launches a read-only weekly cloud agent security audit of a bot fleet's code repo.

## 10. Upstream Credits

- **Andrej Karpathy — [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):** inspiration for the canonical owner wiki pattern in Section 3 and [user-wiki](https://github.com/rxshah/user-wiki).
- **poteto — [pstack](https://github.com/cursor/plugins/tree/main/pstack):** adversarial interrogation, blast-radius, verification, formal checks, and engineering principles used by [RI](https://github.com/rxshah/RI).
- **Cursor — [continual-learning](https://github.com/cursor/plugins/tree/main/continual-learning):** transcript-to-memory distillation workflow referenced by [RI](https://github.com/rxshah/RI).
- **Matt Van Horn — [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (MIT):** upstream research method adapted in [last30days](https://github.com/rxshah/last30days).
- **April Zhu — [tinycharts](https://april-zhu.com/tinycharts):** hand-drawn playable diagrams referenced by [RI](https://github.com/rxshah/RI) (not bundled here due to its personal-use license).
- **[@Multi_Serio_Ai](https://x.com/Multi_Serio_Ai):** visual style and prompt behind [grokbot-icon](https://github.com/rxshah/grokbot-icon).
