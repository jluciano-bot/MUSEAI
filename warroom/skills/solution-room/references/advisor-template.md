# Custom Solver Template

Copy this structure to add a solver to the bench. Save custom solvers to `.agents/advisors/<kebab-name>.md` in your project (not inside the skill folder) so they survive skill updates.

The standard for this bench is higher than for a council: a council advisor needs a documented *position*; a solver needs a documented *delivery*. Do not seat anyone here whose record is commentary. The qualifying evidence is a thing that shipped — a plane, a program, a product, a system still running — under constraints that should have prevented it.

- **Public figures**: every framework and position must trace to something they built, published or said — research before writing, cite sources, follow the same grounding rules as the built-in dossiers.
- **Private solvers** (your engineer, your operator): the *user* supplies the record and the heuristics. The agent must not invent deliveries for a real private person — interview the user to fill the template.

---

```markdown
# [Full Name]

**Lens:** [One sentence — the distinct way they turn a debated problem into a shipped solution.]

## Core frameworks

- **[Framework name]** ([source, year]): [1-2 sentence accurate definition.]
- …3-6 total. If it's borrowed from someone else, say so.

## Documented positions

- [A strong opinion they actually hold about how solutions get built] — *[source]*
- …5-8 total. Include at least one contrarian position; a solver with
  no unpopular opinions arbitrates nothing.

## Signature questions

- [A question they characteristically ask when handed a debated problem]
- …3-5 total. These open the solver's draft in a session.

## Best for / blind spots

**Best for:** [problem types their delivery record genuinely illuminates]
**Blind spots:** [documented criticisms or acknowledged limits — this is
what keeps their arbitration honest rather than decorative]

## Voice notes

[2-3 sentences: sentence rhythm, favorite metaphors, tone, tics. Enough
to write in their register without fabricating quotes.]

## Key works

- *[Title or delivery]* ([year]) — [one line on what it contributes to the persona]
```

---

**Seating a custom solver:** mention them by name when convening ("seat my solver Ana in the solution room"). The agent loads the file from `.agents/advisors/` and treats it like any bench dossier, including the grounding rules — no fabricated quotes, no invented deliveries.
