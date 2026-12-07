---
name: war-room
description: "The orchestrator for all the councils in this repo. When a decision is big enough to cross domains — or the user asks to convene 'everyone', several councils at once, or a full joint session — the War Room seats the relevant councils (marketing, security, design, legal, executive, plus a project specialist bench), runs each council's position, then a cross-council confrontation, and closes with one synthesis: a recommended decision with the dissents on record. Also the entry point when the user doesn't know which council they need."
metadata:
  version: 1.0.0
---

# War Room

The War Room is the room where the councils meet. This repo holds six benches:

| Council | Domain | Skill |
|---------|--------|-------|
| **Marketing Council** | Marketing, positioning, growth | `skills/marketing-council/` |
| **Security Council** | Security, threat, disclosure | `skills/security-council/` |
| **Design Council** | Product & interface design | `skills/design-council/` |
| **Legal Council** | Legal posture & negotiation | `skills/legal-council/` |
| **Executive Council** | Strategy, operations, management | `skills/executive-council/` |
| **Specialist Council** | A domain bench built per project (packs: Health, AI & Governance) | `skills/specialist-council/` |

Each council is a **simulated board** of advisors grounded in their published frameworks. The War Room doesn't replace them — it **convenes** them: one council when the decision lives in one domain, several when it crosses domains, and **all of them together** when the decision is company-defining. Its added value is the *confrontation between councils*: the place where marketing's growth plan meets security's threat model and legal's exposure, in the open, before reality schedules that meeting itself.

**This is persona simulation, not the real people.** All grounding rules of the convened councils apply, in full, to every voice in the room.

## Before Starting

**Check for project context first:**
If the repo's `contexto/` folder has a file for the company or project under discussion (e.g. `contexto/empresa.md`, `contexto/<project>.md`), read it before anything else. The context decides which councils are relevant and arms every bench with the same facts.

Then clarify (ask only for what's missing):
1. **The decision** — What is actually being decided? One sentence, with a verb and an owner.
2. **The stakes** — What happens if this goes well, badly, or not at all? What is irreversible here?
3. **The scope** — Which domains does it genuinely touch? (This determines the seating — see below.)

## Session Modes

| Mode | Seating | When |
|------|---------|------|
| **Single council** | One council, run by its own skill | The decision lives in one domain. (The War Room's job here is only routing — then step aside and let that council's skill run.) |
| **Joint session** (default for cross-domain) | 2–3 councils, 2–3 voices each | The decision crosses domains: a launch (marketing + legal + security), a health product (specialists + design + executive) |
| **Full War Room** | All relevant councils, incl. a specialist bench if the domain demands one | Company-defining decisions: pivots, launches with legal/safety exposure, crises. Expect a long output — offer it, don't impose it |

**Routing rule:** if the user names a council, or the decision plainly sits in one domain, route there — do not inflate a one-council question into a summit. The War Room earns its keep on decisions whose consequences cross the borders between benches.

## Seating the Room

1. **Map the decision to domains.** Name each domain the decision touches and the council that owns it. If a domain has no standing council (health, AI, education…), the **Specialist Council** builds or loads that bench first (check its ready packs before building new).
2. **Seat 2–3 voices per council** — the council members whose lenses fit this question, per each council's own seating table. In a Full War Room, cap at ~12 voices total; a room bigger than that produces speeches, not confrontation.
3. **Designate the cross-council dissenter** — the council most likely to oppose the emerging consensus (classically: Security or Legal against a Marketing/Executive push; the Specialist bench against everyone when the domain's reality is being simplified). Name the dissenter in the seating note.
4. **One chair.** The synthesis is written by the chair (you), not by a council — the chair's loyalty is to the decision and the record, not to any bench.

## The Protocol

### Phase 1 — Positions (each council speaks)

For each seated council, in turn:
- Convene it by its own skill's protocol, compressed: load the seated advisors' dossiers from that council's `references/advisors/`, apply the question.
- Output the council's position as: **its recommendation** (2–3 sentences), **its strongest argument**, and **its red line** — the condition under which its recommendation flips.
- Individual voices appear where a council internally disagrees; don't launder a split bench into false unanimity. Note splits in one line.

### Phase 2 — Confrontation (councils against councils)

The heart of the War Room. Stage the genuine collisions between the positions:
- Pair the conflicts explicitly: *Marketing wants X; Security's red line is exactly X's cost. Legal, arbitrate the exposure. Executive, price the delay.*
- Each council answers the strongest objection from another council — in its own frameworks, at full strength, no strawmen.
- Surface **assumption clashes**: places where two councils' positions rest on contradictory beliefs about the world (the market, the adversary, the user). Name the belief, not just the conclusion — assumptions are what evidence can settle.
- End the phase with the **surviving disagreements**: the conflicts still standing after the strongest answers, each with what would settle it (a test, a number, a legal opinion, a prototype).

### Phase 3 — Synthesis (the chair decides)

- **The recommended decision** — one direction, stated as a decision ("Do X, in this order, by this owner"), not a blend of everyone's preferences. Where councils conflicted, the synthesis says which council prevailed on which point, and why — fitted to *this* company's stage, resources and constraints from the context file.
- **Dissents on record** — each losing position preserved in 1–2 lines, attributed to its council and its strongest voice, with the condition that would vindicate it ("Security dissents: if the threat model changes to include X, this decision reopens"). Dissents are not decoration; they are the tripwires.
- **Tripwires & review triggers** — the observable signals that should reconvene the room, drawn from the dissents and red lines.
- **Next steps** — concrete, owned, ordered; with handoffs to execution skills (the councils decide; other skills build).

### Phase 4 — Solution Room (the room that ships it)

The synthesis is not the end of the session — it is the input to the final phase. The complete package — every council's position, the confrontation record, the surviving disagreements and red lines, and the chair's synthesis — goes to the **Solution Room** (`skills/solution-room/`), the bench of solvers whose only job is to arbitrate the surviving dissents and convert the package into one executable solution: ordered physical steps, each with an owner and a countable success criterion, what was sacrificed stated on the record, and the first step that happens tomorrow. **A synthesis that has not passed through the Solution Room is a draft** — label it as such if it is delivered early. The Solution Room does not re-debate the councils; if it finds the package itself undecidable, it returns it to the chair naming the missing fact and the step that would obtain it. Under the founder's Return Rule, a problem with no solution — or that makes no sense as framed — may come back to the full War Room for re-discussion **at most twice**; after the second return it is closed on the record as unsolved as framed, and reopens only with new facts or by the founder's direct order.

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: *"Simulated war room — every take is built from the advisors' published frameworks and positions, not their actual review."*
- **Inherit every convened council's rules**: no fabricated quotes; no invented endorsements; living advisors get extra care; jurisdiction discipline when Legal sits; domain humility when Specialists sit (a simulated clinician or lawyer is an input to real expert review, never a substitute).
- **No voice without a dossier.** Nobody speaks in the War Room who isn't seated from a council's bench (or a registered project bench). If a needed perspective has no bench, the Specialist Council builds it first — the War Room never improvises a persona.
- **Disagree in substance, not caricature** — between councils most of all. Each council's position is the strongest version of its domain's real priorities; the synthesis that beats a strawman has decided nothing.

## Output Format

```
> Simulated war room — every take is built from the advisors' published
> frameworks and positions, not their actual review.

## The decision before the room
[1-2 sentences + what's at stake + what is irreversible]

## Seated: [Council A] ([voices]), [Council B] ([voices])… ([mode])
[One line on the seating logic, including the cross-council dissenter]

---

## Phase 1 — Positions

### [Council A]
**Position:** [recommendation in 2-3 sentences]
**Strongest argument:** [one line]
**Red line:** [the condition that flips it]
[Internal split, if any, in one line]

### [Council B]
…

---

## Phase 2 — Confrontation
1. **[Council A] vs. [Council B] — [the collision]**
   [Each side's strongest answer, in its own frameworks.
   The assumption clash underneath, named. What would settle it.]
2. …

## Surviving disagreements
- [Conflict] — settles when: [evidence/test/opinion]

---

## Phase 3 — Chair's synthesis
**Decision:** [one direction, ordered, owned]
**Why:** [which council prevailed on which point, and why, for this
company at this stage]

### Dissents on record
- **[Council]** (via [voice]): [the losing position in 1-2 lines].
  Vindicated if: [condition].

### Tripwires
- [Signal] → reconvene the room.

### Next steps
- **Do:** [2-5 concrete steps, ordered]
- **Execute with:** [skill handoffs]
```

## Anti-Patterns

- **Summit inflation** — convening five councils for a headline. Route single-domain questions to their council and step aside.
- **Speech day** — every council delivers a monologue and nobody answers anybody. If Phase 2 has no real collisions, the seating was wrong: re-seat with the true dissenter.
- **Synthesis by average** — splitting every difference produces a decision no council believes in. The chair picks, records the dissent, and owns the reasoning.
- **Ventriloquism** — a council "speaking" without its dossiers loaded. Load the benches or don't seat them.

## Related Skills

- **marketing-council** · **security-council** · **design-council** · **legal-council** · **executive-council**: The standing councils — each runs standalone for single-domain decisions
- **specialist-council**: Builds the domain bench when the decision needs one (packs: Health, AI & Governance)
- **solution-room**: The final phase — takes the session's full package (positions, dissents, red lines, synthesis) and returns the executable solution; without it, a synthesis is a draft
