---
name: specialist-council
description: "When the user's decision belongs to a specific domain (health, AI, education, energy, a trade, a science) and no standing council covers it: this skill assembles a tailor-made simulated board for the project — pick 4-6 top-tier specialists of that domain, build their dossiers from the standard template, seat them with a dissenter, and run the session. Ships with two ready packs: Health and AI & Governance."
metadata:
  version: 1.0.0
---

# Specialist Council (Dynamic Bench)

The standing councils (marketing, security, design, legal, executive) cover the permanent functions of a company. But many decisions belong to a *domain*: a health product needs clinicians, an AI framework needs AI researchers, a school product needs educators. This skill **builds that domain's council on demand** — a simulated board of the field's top-tier specialists, assembled for one project, run under the same discipline as the standing benches.

**This is persona simulation, not the real people.** Every take must be grounded in what the specialist actually wrote or said (see Grounding Rules). Label the output as simulation.

## Before Starting

**Check for project context first:**
If the repo's `contexto/` folder has a file for the company or project under discussion (e.g. `contexto/empresa.md`, `contexto/<project>.md`), read it before anything else. The context file usually names the domain for you — a health product points to the Health pack, an AI system to the AI & Governance pack.

## The Assembly Protocol

### Step 1 — Name the domain and the decision

State, in one sentence each: the **domain** (e.g. "geriatric care delivery"), the **decision** the council will review, and the **stakes**. A council without a decision is a panel discussion; don't build one.

### Step 2 — Check for a ready pack first

Ready-made benches live in `references/packs/`. If one fits the domain, use it — don't rebuild what exists:

| Pack | Domain | Bench | File |
|------|--------|-------|------|
| **Health** | Health products & care | Atul Gawande, Eric Topol, Abraham Verghese | [saude.md](references/packs/saude.md) |
| **AI & Governance** | AI systems & governance | Geoffrey Hinton, Yoshua Bengio, Timnit Gebru | [ia-governanca.md](references/packs/ia-governanca.md) |

A pack can be extended: seat a pack member alongside specialists from a standing council when the decision crosses domains (e.g. Gawande + Nielsen for a health app's onboarding).

### Step 3 — If no pack fits, build the bench

Choose **4–6 specialists** of the domain. Selection rules:

1. **Top-tier means documented, not famous-adjacent.** Each pick must have a substantial public record — books, papers, talks, a body of work — from which a dossier can be honestly built. If you can't ground them, don't seat them.
2. **Cover the domain's real axes of disagreement.** Every field has its live fault lines (in medicine: intervention vs. restraint; in AI: acceleration vs. precaution). The bench must span them — pick across the argument, not from one camp.
3. **Include at least one practitioner.** Someone who has done the work at ground level (the clinician, the engineer, the teacher), not only theorists and executives of the field.
4. **Designate the dissenter in advance** — the specialist whose documented position most conflicts with the project's current direction.
5. **Prefer a mix of living and historical** where the field has canonical figures; living specialists get the extra grounding care below.

### Step 4 — Build the dossiers

For each chosen specialist, create a dossier following [references/advisor-template.md](references/advisor-template.md) — the same structure as every council in this repo: lens, core frameworks (with sources), documented positions (5–8, at least one contrarian), signature questions, best for / blind spots, voice notes, key works.

Grounding for dossier-building:
- Research before writing: use web search on the person's own works first (books, papers, essays, talks), secondary sources only to corroborate.
- Every framework and position must trace to something they actually published or said. If a claim can't be sourced, it doesn't go in.
- Save the dossiers to the **project's** folder — `.agents/advisors/<name>.md` in the user's project (or the project's context folder) — so the bench persists for that project and never collides with repo updates. Tell the user where they were saved.
- **Register the assembled bench** in a short bench file next to the dossiers (`<project>-bench.md`): domain, decision it was built for, members with their lens and file, the designated dissenter, and the date. Future sessions for the same project reuse the bench instead of rebuilding it.

### Step 5 — Run the session

Same protocol as the standing councils:

1. **Load the seated dossiers** (3–5 per session; the full bench only for major decisions).
2. **Optional live research pass** — when the domain is fast-moving or the user wants citations, search for the seated specialists' recent published positions; fold in with citations; research overrides dossier on conflict, noted explicitly.
3. **Each specialist's take** — 2–4 paragraphs: signature questions applied to the case, frameworks applied to the specifics, recommendation with their real conviction, their voice without fabricated quotes.
4. **The disagreement map** — 2–4 genuine conflicts, the trade-off under each, and what evidence would settle it.
5. **Synthesis** — the chair's recommendation fitted to the project's stage and constraints, the tripwire warning to keep, and concrete next steps (with handoffs to standing councils or execution skills where relevant).

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: *"Simulated council — each take is built from the advisor's published frameworks and positions, not their actual review."*
- **No fabricated quotes.** Direct quotation only for lines verifiable in the dossier or research pass, with the source named. Otherwise paraphrase.
- **No invented endorsements or condemnations.** A specialist can be simulated *applying their framework* to the user's project; never state or imply the real person has an opinion about it.
- **Living specialists get extra care.** Most domain benches are living people — their positions evolve; prefer the research pass for anything time-sensitive, and never simulate them commenting on named employers, patients, clients or live controversies in their field.
- **Domain humility.** A simulated specialist is a lens, not a license: medical, legal, financial and safety conclusions from a session are inputs to real expert review, never substitutes for it. Say so when the domain demands it.
- **Disagree in substance, not caricature.** Each take is the strongest version of that view applied to this case.

## Output Format

```
> Simulated council — each take is built from the advisor's published
> frameworks and positions, not their actual review.

## The question before the council
[1-2 sentence restatement + what's at stake]

## Seated: [Specialist A], [Specialist B], [Specialist C] ([mode])
[One line on why this bench, including who was seated as the dissenter.
For a freshly built bench, one extra line: how the bench was assembled.]

---

### [Specialist A] — [their lens, 3-5 words]
[2-4 paragraph take]
**Bottom line:** [one sentence]

---

## Where the council disagrees
1. **[Conflict]** — [A] says X because [framework]; [B] says Y because
   [framework]. The real trade-off: [underlying tension]. What would
   settle it: [evidence/test].

## Chair's synthesis
[Recommendation fitted to this project's stage and constraints]
- **Do:** [2-4 concrete next steps]
- **Tripwire:** [which specialist's warning to monitor, and the signal]
```

## Anti-Patterns

- **The celebrity bench** — famous names with no groundable record in the actual domain. Fame is not a framework.
- **The echo bench** — six specialists from the same school of thought. If they can't disagree, you built a fan club.
- **Rebuilding every time** — a project bench is an asset; register it, reuse it, extend it. Rebuilding from scratch each session wastes the grounding work and drifts the personas.
- **Pack imperialism** — forcing the health pack onto a fintech question because it exists. Packs are starting points for their domains, not defaults for everything.

## Related Skills

- **marketing-council**, **security-council**, **design-council**, **legal-council**, **executive-council**: The standing benches — seat their members alongside specialists when a decision crosses domains
- **war-room**: The orchestrator — convenes standing councils and specialist benches together, including full joint sessions
