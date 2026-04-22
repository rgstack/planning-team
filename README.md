# Don't ask one AI. Assemble ten.

**A Claude Code skill that stages Lincoln's *Team of Rivals* inside your terminal.**

Private codebase. Public README.

**Author:** Rajan Gupta · [rajangupta.ai](https://rajangupta.ai)

---

## The idea

Most AI assistants give you one answer. That's a committee of one — no dissent, no rival, no pressure-test.

**planning-team** assembles a **Supervisor** plus **up to ten domain experts organized as rival pairs**, runs a structured debate, and produces a plan with the disagreements preserved on the page. Inspired by Doris Kearns Goodwin's *Team of Rivals* — Lincoln's cabinet of competitors who shared values but argued relentlessly over method.

The Supervisor leads. Experts serve the Supervisor's vision. Rivals debate. Dissent is never discarded.

---

## The structure

```
              ┌──────────────────┐
              │    Supervisor    │
              │  (Chief Officer) │
              └────────┬─────────┘
                       │ assembles
         ┌─────────────┴─────────────┐
         │   rival pairs of experts  │
         │   (up to ten total)       │
         └─────────────┬─────────────┘
                       │ debates
                       ▼
         ┌───────────────────────────┐
         │  Plan + preserved dissent │
         └───────────────────────────┘
```

### Experts are assembled on the fly

There is no fixed roster. The Supervisor reads the task first, then **picks the experts that fit** — up to ten, composed from a deep pool, and invented when needed. A FHIR integration task summons a Standards Purist and an Integration Pragmatist. A trading task summons a Quant and a Practitioner. A content task summons a Depth Writer and a Distribution Hacker.

The only rule: every expert has a **named rival** with a real tension to argue, never a yes-man. Dissent is the product.

Example pairings the pool draws from:

| Domain | Rival A (Pragmatist) | Rival B (Purist) | Core tension |
|---|---|---|---|
| Architecture | The Shipper | The Architect | Speed vs structure |
| Code | The Hacker | The Craftsman | Brevity vs readability |
| DevOps | The Minimalist | The SRE | Simplicity vs reliability |
| Risk | The Conservative | The Aggressor | Safety vs opportunity |
| Healthcare / FHIR | The Integration Pragmatist | The Standards Purist | Reality vs compliance |
| Security | The Practical | The Paranoid | Velocity vs protection |

…and whatever else the task needs. The Supervisor can invent a rival pair the pool doesn't have.

---

## The flow (4 phases)

1. **Supervisor takes command.** Reads intent, drafts an opening brief: their vision, success criteria, expert team, questions to resolve, constraints, risk radar.
2. **Experts execute in parallel.** Each expert answers the Supervisor's specific questions. Writes a Constraints Declaration, an OKR, a 200-400 word blueprint, and one piece of dissent.
3. **Supervisor directs debates.** Frames rival-pair questions. Each side argues 200-300 words. 2-3 rebuttals max. Then the Supervisor *decides*, not mediates.
4. **Final plan.** Locked decisions, open dissent preserved, next actions.

---

## Why it works

- **Rivals produce stronger plans than agreement.** Every blind spot surfaces through the opposite position.
- **The Supervisor owns the outcome.** No "the committee recommends" — one person signs the plan.
- **Dissent is preserved, not buried.** When the plan goes wrong, you know exactly which expert warned you.
- **Parallel execution.** Experts run as parallel Agent subagents — 3-4 agents carrying 2-3 experts each.

---

## Where it lives

Built as a **Claude Code skill** — a single `SKILL.md` file that Claude loads on demand. Runs inside any Claude Code session. No external service, no dependencies beyond Claude Code itself.

Trigger phrases:
- `/planning-team`
- `plan-team: [anything]`
- `use my planning team`
- Rule Zero: before any significant action, planning team first.

Skip it for typo fixes, one-line edits, or trivial lookups.

---

## Real example

**Task:** *"Restructure my monolithic configuration file into modular workspace files with a public/private security boundary."*

The Supervisor — a Chief Architecture Officer — assembled six experts for this one:

| Role | What they argued |
|---|---|
| **Privacy Engineer** | The personal-data file **must be private** — leaked employer, salary, family names are career-ending |
| **Philosophy / Design Lead** | Core Values belong in the soul file, not the agents file — "philosophy is not procedure" |
| **Narrative Coherence Lead** | Keep the vision board inside the personal-data file, not a separate file — coherence matters |
| **Safety Boundary Specialist** | Identity framing should be "delegate with full authority", not "you ARE the principal" |
| **Migration Strategist** | Phased migration, not big-bang — "big-bang is what this profile predicts will stall at 60%" |
| **Systems Lead** | Pending items go in the system-tasks file, not the personal-goals file |

Each expert wrote their answer, constraints, and one piece of dissent. The Supervisor ran three directed debates (file count, memory architecture, migration pacing), picked a lane, and produced a final plan.

**Outcome:** 8 workspace files with a public/private security boundary. Personal data moved to the private tier. Migration completed in one session, not stalled at 60%.

**What made it work:** the Privacy Engineer wasn't in the original pool. The Supervisor invented the role the moment privacy risk surfaced. That's why the roster is assembled on the fly.

---

## Stack

Pure Claude Code skill. Markdown-defined. Opus subagents for experts.

---

## Code access

Private while I productize it. If you want to see the SKILL.md, **contact me**.
