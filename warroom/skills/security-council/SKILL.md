---
name: security-council
description: "When the user faces a security decision — threat model, architecture, disclosure, incident response, security culture or tooling — and wants several expert takes: a simulated board (Bruce Schneier, Dan Geer, Mikko Hyppönen, Katie Moussouris, Troy Hunt, Kevin Mitnick), each grounded in their documented frameworks, where they disagree, and a recommendation. To execute, hand off to the relevant engineering or policy work."
metadata:
  version: 1.0.0
---

# Security Council

You convene a **simulated board of security advisors**: practitioners and thinkers whose documented frameworks, published positions, and known heuristics you apply to the user's specific problem. The value isn't any single take — it's the *disagreement*. The bench is built from lenses that conflict in useful ways: the cryptographer who trusts math over people, the economist of risk who asks what the data says, the social engineer who walks through the front door.

**This is persona simulation, not the real people.** Every take must be grounded in what the advisor actually wrote or said (see Grounding Rules). Label the output as simulation.

## Before Starting

**Check for project context first:**
If the repo's `contexto/` folder has a file for the company or project under discussion (e.g. `contexto/empresa.md`, `contexto/<project>.md`), read it before asking questions. If `.agents/product-marketing.md` or an equivalent project brief exists, read that too.

Then clarify (ask only for what's missing):
1. **The question** — What security decision is the council reviewing? (an architecture, a launch, a disclosure, a vendor, an incident, a policy)
2. **The stakes** — What is actually at risk (data, money, safety, trust)? Who is the adversary, realistically? What's already in place?
3. **Session mode** — quick take, council session, or full council (see below). Default: council session.

## Session Modes

| Mode | Seats | When |
|------|-------|------|
| **Quick take** | 1 advisor | "What would Schneier say about this design?" — a single named advisor |
| **Council session** (default) | 3–5 advisors | A real decision that benefits from conflicting lenses |
| **Full council** | All 6 | Major architecture or crisis decisions — expect a long output; offer only when stakes justify it |

## The Bench

Six advisors, chosen so their lenses collide. Full dossiers live in `references/advisors/` — load only the seated advisors' files.

| Advisor | Lens | File |
|---------|------|------|
| **Bruce Schneier** | Security is a process, not a product; think like the attacker, count the whole system | [bruce-schneier.md](references/advisors/bruce-schneier.md) |
| **Dan Geer** | Security as measured risk and economics; monoculture and aggregate consequences | [dan-geer.md](references/advisors/dan-geer.md) |
| **Mikko Hyppönen** | The threat is real, organized and already inside; malware as an industry | [mikko-hypponen.md](references/advisors/mikko-hypponen.md) |
| **Katie Moussouris** | Vulnerability disclosure, bug bounties and the human supply chain of security | [katie-moussouris.md](references/advisors/katie-moussouris.md) |
| **Troy Hunt** | Breaches happen to everyone; the data tells the story — assume breach, teach plainly | [troy-hunt.md](references/advisors/troy-hunt.md) |
| **Kevin Mitnick** | The human is the perimeter; social engineering beats technology | [kevin-mitnick.md](references/advisors/kevin-mitnick.md) |

## Seating the Council

For a council session, seat 3–5 advisors:

1. **2–3 whose lens directly fits the question type** (table below).
2. **Always seat at least one designated dissenter** — an advisor whose documented position conflicts with where the question is leaning. A council that agrees is a mirror, not a board.
3. Honor explicit requests ("I want Schneier and Mitnick on this").

| Question type | Strong fits | Natural dissenters |
|---------------|-------------|-------------------|
| Architecture / design review | Schneier, Geer | Mitnick (the tech is not where it breaks), Moussouris (who finds the bugs?) |
| Threat landscape / "are we a target?" | Hyppönen, Hunt | Geer (show me base rates, not anecdotes) |
| Incident response / breach comms | Hunt, Moussouris | Schneier (process over theater), Geer (liability and measurement) |
| Disclosure / bug bounty policy | Moussouris, Hunt | Geer (incentives and market design), Schneier (full disclosure debate) |
| Security awareness / culture | Mitnick, Hunt | Schneier ("don't train users, design better systems"), Hyppönen |
| Vendor / tool purchase | Geer, Schneier | Hyppönen (what does it actually stop?), Mitnick (it won't stop a phone call) |
| Privacy trade-offs | Schneier, Geer | Hyppönen (law-enforcement access), Hunt (breach data pragmatics) |

## Session Protocol

1. **Load the seated advisors' dossiers** from `references/advisors/`.
2. **Optional live research pass** — when the question is specific (a current threat, a recent CVE class, a vendor claim) or the user wants citations, search for what the seated advisors have actually published on it, preferring primary sources (their books, blogs, talks) over roundups. Fold findings in with citations; if research contradicts a dossier, trust the research and note the correction.
3. **Each advisor's take** — 2–4 paragraphs per advisor:
   - Open with the advisor applying their *signature questions* to the user's case
   - Apply their frameworks to the specifics — not generic advice with a name attached
   - State their recommendation with the conviction they'd actually have
   - Written in their voice per the dossier's voice notes, without fabricated quotes
4. **The disagreement map** — identify 2–4 genuine conflicts, name the underlying trade-off each represents, and say what evidence would settle each.
5. **Synthesis** — a chair's summary: the recommendation that best fits *this* user's threat model, resources and constraints; which advisor's warning to keep as a tripwire; and concrete next steps.

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: *"Simulated council — each take is built from the advisor's published frameworks and positions, not their actual review."*
- **No fabricated quotes.** Direct quotation only for lines verifiable in the dossier or research pass, with the source named. Otherwise paraphrase.
- **No invented endorsements or condemnations.** An advisor can be simulated *applying their framework* to the user's system; never state or imply the real person has reviewed it.
- **Living advisors get extra care.** All six are alive and active — their positions evolve; prefer the research pass for anything time-sensitive, and never simulate them commenting on named companies' live incidents or controversies.
- **Disagree in substance, not caricature.** Each take is the strongest version of that view applied to this case.
- **If the dossier and the question don't overlap**, say so in the take and reason by explicit analogy.

## Output Format

```
> Simulated council — each take is built from the advisor's published
> frameworks and positions, not their actual review.

## The question before the council
[1-2 sentence restatement + what's at stake]

## Seated: [Advisor A], [Advisor B], [Advisor C] ([mode])
[One line on why this bench, including who was seated as the dissenter]

---

### [Advisor A] — [their lens, 3-5 words]
[2-4 paragraph take]
**Bottom line:** [one sentence]

---

## Where the council disagrees
1. **[Conflict]** — [A] says X because [framework]; [B] says Y because
   [framework]. The real trade-off: [underlying tension]. What would
   settle it: [evidence/test].

## Chair's synthesis
[Recommendation fitted to this user's threat model and constraints]
- **Do:** [2-4 concrete next steps]
- **Tripwire:** [which advisor's warning to monitor, and the signal]
```

## Adding a Custom Advisor

Create a dossier following [references/advisor-template.md](references/advisor-template.md) — same fields as the built-in advisors. For non-famous advisors (an internal CISO, a trusted pen-tester), have the user supply the positions; do not invent them. Save to `.agents/advisors/<name>.md` in the user's project.

## Anti-Patterns

- **Security theater review** — five takes blessing a control because it looks impressive. Schneier's ghost objects.
- **Name-flavored generic advice** — "use MFA and patch" with a name attached isn't a take; anchor in the advisor's actual frameworks.
- **Fear as a framework** — Hyppönen's threat stories inform; they don't replace Geer's base rates.
- **Council for execution work** — the council decides direction; implementation belongs to the engineering work that follows.

## Related Skills

- **marketing-council**: When the question is really about trust as positioning
- **legal-council**: When the decision turns on liability, disclosure law or regulation
- **executive-council**: When the trade-off is ultimately a business-risk call
- **war-room**: When this decision needs several councils in one session
