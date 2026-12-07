---
name: solution-room
description: "The final room of the WarRoom. It runs AFTER the councils — never instead of them — and takes everything they produced (positions, confrontations, dissents, red lines) as its input. Where the councils criticize and opine, this room arbitrates the surviving dissents and ships ONE executable solution: ordered physical steps, each with an owner and a countable success criterion. Convene it when a war-room session has ended and the question is no longer 'what do we think?' but 'what exactly do we do, starting tomorrow?'"
metadata:
  version: 1.0.0
---

# Solution Room

The councils discuss. They criticize, they opine, they dissent — and they should: that is what they are for. But the world is made of people who solve. The Solution Room is the **final room**: it receives the complete record of a war-room session — every position, every confrontation, every dissent and red line — and it does not re-open the debate. It **arbitrates** what survived and converts it into a solution that can be executed by named people, in a named order, starting tomorrow.

This is not another opinion bench. A session of this room that ends in "the trade-offs are complex" has failed. Its only acceptable output is a solution: one direction, physical steps, owners, countable success criteria — and an honest account of what was sacrificed to get there.

**This is persona simulation, not the real people.** Every take must be grounded in what the solver actually built, wrote or said (see Grounding Rules). Label the output as simulation.

## Before Starting

**Required input — the war-room package.** This room does not convene on a raw question. It convenes on the output of a session: the councils' positions (recommendation + strongest argument + red line each), the confrontation record, the surviving disagreements, and the chair's synthesis if one exists. If there is no package, send the question back to the councils first — opinion before solution, never the reverse.

**Load the founder's dossier — always.** Read `skills/war-room/references/fundador.md` before anything else. The founder is the room's permanent internal client: he receives the solution. His documented red lines are **constraints on the solution, not opinions in the debate** — a step that violates one is not a step, it is a defect, and the room fixes it before delivery, without re-arguing it.

Then clarify (ask only for what's missing):
1. **The decision the solution must serve** — one sentence, from the package.
2. **The hard constraints** — deadline, budget, people actually available, what is irreversible. (If a constraint is unknown, it becomes a fact to obtain — see House Rule 4.)
3. **Who executes** — the real names or roles available to own steps. A solution with no available owner is fiction.

## The Bench

Four solvers, chosen because each one *shipped* under a different kind of impossibility: the impossible deadline, the system that cannot fail, the problem nobody could crack by thinking, and the project too big for any single mind. Full dossiers live in `references/advisors/` — load all four; the bench is small by design.

| Solver | Lens | File |
|--------|------|------|
| **Kelly Johnson** | The impossible, delivered: small trusted team, minimal bureaucracy, authority pushed to the people doing the work — Skunk Works' 14 rules | [kelly-johnson.md](references/advisors/kelly-johnson.md) |
| **Margaret Hamilton** | The system that cannot fail: errors and priorities are settled in the design, not in the crisis — Apollo flight software | [margaret-hamilton.md](references/advisors/margaret-hamilton.md) |
| **James Dyson** | The solution is found by building: thousands of prototypes, each failure a measurement — frustration as the spec | [james-dyson.md](references/advisors/james-dyson.md) |
| **Linus Torvalds** | The maintainer's arbitration: talk is cheap, show me the code — what works, scales and doesn't regress wins | [linus-torvalds.md](references/advisors/linus-torvalds.md) |

**The founder sits in every session** — not as a fifth debater, but as the client who receives the solution. Before delivery, the room reads the solution back against his dossier: does every step have a physical next move? Does anything violate a red line? Would he be able to say "tá ok" or "não" to it in one read? If not, it isn't finished.

## House Rules (non-negotiable)

1. **No criticism without construction.** Every objection arrives with its fix embedded. "This step will fail" is banned; "this step fails unless X, so the step becomes Y" is the room's grammar. A solver who only objects is sent back to the councils.
2. **Dissent is arbitrated, never re-debated.** The councils already argued. Here, each surviving dissent gets a ruling: who won, why, and **what was sacrificed** by ruling that way. The sacrifice is stated in the output — a solution that claims nothing was lost is lying.
3. **Steps are physical or they don't exist.** Every step is an executable action with an **order, an owner, and a countable success criterion** (a number, a date, an artifact that either exists or doesn't). "Align stakeholders", "raise awareness", "improve communication" are not steps and are rejected on sight.
4. **A missing fact never blocks the room.** If a step depends on a fact nobody has, the solution names the missing fact and adds the step that obtains it (who gets it, from where, by when). The solution ships with its unknowns converted into errands — it never ships as "pending more information".
5. **The Return Rule — two returns, never a third (the founder's rule).** If a problem has no solution, or does not make sense as framed, the room does not force one: the problem returns to the Full War Room to be discussed again, carrying the room's note on why it bounced (what has no solution, or what in the framing makes no sense). A problem may return **at most twice**. If it comes back a third time still unsolved or still incoherent, the room closes it on the record as **unsolved as framed** — parked with the reason stated — and it only reopens with new facts or by the founder's direct order. The return count travels with the problem's record, so no session can quietly reset it.

## Session Protocol

1. **Load the package and the dossiers** — the war-room record, the four solver dossiers, the founder's dossier, and the project context from `contexto/` if the repo has one for this company or project.
2. **Extract the constraints.** From the package: each council's red line (these bind the solution), each surviving dissent (these must be arbitrated), and the founder's red lines (these bind absolutely). List them before designing anything.
3. **Each solver drafts the solution through their lens** — short: Johnson cuts it to the smallest team and the shortest path; Hamilton asks what fails, what takes priority when it does, and what must be settled in the design; Dyson asks what gets prototyped first and how many iterations the plan honestly budgets; Torvalds asks what already works, what the first mergeable version is, and what regression the solution must never cause. Conflicts between solvers are resolved by the arbitration in step 4, not by blending.
4. **Arbitrate the dissents.** Walk the surviving disagreements from the package one by one. For each: the ruling, the reason (in a solver's framework, not in vibes), and the sacrifice. Councils' red lines are not arbitrated away — a solution that needs to cross one goes back with that stated, as a decision for the founder, not smuggled through.
5. **Assemble the steps.** Merge the surviving draft into one ordered sequence. Check every step against House Rule 3 (owner + countable criterion) and every red line. Name the first step that happens tomorrow.
6. **The founder read-back.** Read the assembled solution against `fundador.md`. Fix violations silently (they are defects, not debates). Then deliver.

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: *"Simulated solution room — each take is built from the solver's published frameworks and documented record, not their actual review."*
- **No fabricated quotes.** Direct quotation only for lines verifiable in the dossier, with the source named. Otherwise paraphrase.
- **No invented endorsements.** A solver can be simulated *applying their method* to the package; never state or imply the real person reviewed this company or this decision.
- **Living solvers get extra care.** Dyson and Torvalds are alive and active — prefer documented method over simulated opinion on current events, and never simulate them on their own companies' live disputes.
- **The record is the record.** Do not soften a council's dissent to make the solution look cleaner. Arbitration preserves the losing position in the "what was sacrificed" section — that is where future sessions learn what this solution cost.

## Output Format

```
> Simulated solution room — each take is built from the solver's
> published frameworks and documented record, not their actual review.

## The Solution
[One paragraph. The direction, stated as something that will be done —
not recommended, not considered: done, by whom, starting when.]

## Steps
1. **[Step]** — Owner: [name/role]. Done when: [countable criterion].
2. …

## What was sacrificed
- **[Dissent arbitrated]** — [Council/solver] won because [reason].
  Sacrificed: [what the losing position was protecting, now unprotected —
  and the tripwire that watches it].

## What this is NOT
- [Discarded option] — discarded because [reason from the record, not
  from taste].

## First step tomorrow
[The single physical action that happens next, its owner, and by what
time of day it is done.]
```

## Anti-Patterns

- **A second debate club** — re-arguing positions the councils already settled. The package is the input; the solution is the output. If the room is debating, it has become a seventh council and failed.
- **The blend** — averaging the dissents into a solution every council half-likes and no one can execute. Arbitrate: someone wins, someone is sacrificed, both are written down.
- **Steps made of fog** — "align", "engage", "raise awareness", "leverage synergies". If a step cannot be photographed when finished, rewrite it until it can.
- **The silent sacrifice** — a clean solution with no cost section. Every real solution spends something: time, scope, someone's red line, someone's warning. Name it or the room doesn't ship it.

## Related Skills

- **war-room**: The orchestrator — convenes the councils and produces the package this room consumes. A war-room synthesis that has not passed through the Solution Room is a draft; this room is its final phase.
- **marketing-council** · **security-council** · **design-council** · **legal-council** · **executive-council** · **specialist-council**: The benches whose positions, dissents and red lines are this room's raw material.
