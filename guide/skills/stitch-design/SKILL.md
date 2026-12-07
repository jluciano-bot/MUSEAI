---
name: stitch-design
description: "Screen design craft adapted from Google's stitch-skills (google-labs-code/stitch-skills) for agents WITHOUT access to the Stitch MCP: turn vague UI ideas into precise screen prompts, apply anti-generic design taste rules, keep a DESIGN.md as the project's single source of truth, and convert approved screen designs into React Native components (theme tokens first, visual audit always). Use when designing app screens, generating screen mockups, or turning mockups into React Native/Expo code."
---

# Stitch Design — adapted

Adapted from the open-source [stitch-skills](https://github.com/google-labs-code/stitch-skills)
by Google Labs (skills: `enhance-prompt`, `taste-design`, `design-md`,
`stitch::react-native`). Those skills drive Google Stitch through its
MCP server. This adaptation keeps the craft — prompt engineering,
design taste, design-system discipline, design-to-code conversion —
and drops everything that requires the Stitch MCP, which this agent
does not have. Screen mockups here are generated with the agent's own
image pipeline; final screens are real code.

## Step 1 — Enhance the prompt before generating anything

Never generate a screen from a vague idea. First assess what is
missing, then rewrite the request as a precise prompt:

| Element | Check for | If missing |
| --- | --- | --- |
| Platform | mobile / web / desktop | infer from the project |
| Page type | home, form, list, detail… | infer from the description |
| Structure | sections in order | create a numbered structure |
| Visual style | mood adjectives | amplify the vibe (below) |
| Colors | names + hex + roles | take from DESIGN.md or propose |
| Components | proper UI terms | translate vague words (below) |

Vague → specific vocabulary:

| Vague | Enhanced |
| --- | --- |
| "menu at the top" | "navigation bar with logo and menu items" |
| "button" | "primary call-to-action button" |
| "list of items" | "vertical list with thumbnails" / "card grid" |
| "form" | "form with labeled input fields and a submit button" |
| "picture area" | "hero section with full-width image" |
| "modern" | "clean, minimal, generous whitespace" |
| "professional" | "sophisticated, trustworthy, subtle shadows" |
| "dark mode" | "dark theme, high-contrast accents on deep backgrounds" |

Output format of the enhanced prompt:

```text
[One line: the screen's purpose and vibe]

DESIGN SYSTEM (REQUIRED):
- Platform: Mobile, mobile-first
- Theme: [Light/Dark], [style descriptors]
- Background: [Name] (#hex)
- Primary Accent: [Name] (#hex) for [role]
- Text Primary / Secondary: [Name] (#hex)

Page structure:
1. [Section — components and content]
2. [...]
```

Colors are always written as `Descriptive Name (#hexcode) for role`.

## Step 2 — DESIGN.md is the single source of truth

If the project has a `DESIGN.md`, read it before any screen work and
inject its palette, typography, and component rules into every
prompt (the DESIGN SYSTEM block above). If it does not have one and
the project will have more than two screens, create it. A DESIGN.md
encodes:

1. **Atmosphere** — position on three spectrums, each 1–10:
   Density (airy → cockpit-dense), Variance (symmetric →
   asymmetric), Motion (restrained → cinematic). Default baseline
   when nothing is known: Variance 8, Motion 6, Density 5 — then
   adapt to the product and its audience.
2. **Color calibration** — every color with name, hex, and role.
3. **Typographic architecture** — stacks, scale, hierarchy rules.
4. **Component behaviors** — buttons, cards, inputs, with states.
5. **Layout principles** — grid, spacing philosophy, safe zones.
6. **Motion philosophy** — per the Guide's
   `design-motion-principles` skill (that skill governs motion;
   this one does not duplicate it).
7. **Anti-patterns** — the project's explicit banned list.

## Step 3 — Taste rules (anti-generic)

Defaults from the upstream skill. A project's own DESIGN.md, brand,
and accessibility requirements override them — e.g. an
accessibility-first product (large type, strong contrast, calm
motion, predictable layout) beats the variance/motion defaults
every time.

- Maximum **one accent color**; saturation below 80%.
- The "AI purple/blue neon" look is banned: no purple button glows,
  no neon gradients.
- Neutral bases (zinc/slate family) with a single high-contrast
  accent; one palette for the whole product — no warm/cool drift.
- Never pure black `#000000` — use off-black / zinc-950 / charcoal.
- Typography: hierarchy through weight and color, not screaming
  sizes; body text max ~65 characters per line, relaxed leading.
- Fonts with character over defaults: Geist, Outfit, Cabinet
  Grotesk, Satoshi. `Inter` only when the product's own design
  system already uses it. Generic serifs (Times, Georgia, Garamond)
  banned; serif is banned outright in software UIs and dashboards.
- At high density (7+), numbers in monospace.

## Step 4 — Generate, then audit visually

Generate the mockup from the enhanced prompt. Then **look at the
result before showing it**: check it against the prompt, the
DESIGN.md, and the taste rules. If it needs another pass, name the
single exact change and regenerate — never resend a near-identical
result, and stop after two unchanged attempts and say so.

## Step 5 — Convert the approved design to React Native

Adapted from `stitch::react-native`, minus its MCP retrieval phase:

1. **Theme first.** Extract every color, font size, spacing, and
   radius from the approved design into the project's theme file.
   No hardcoded hex values in screens — a screen that hardcodes a
   color is not done.
2. **Map layout to primitives.** Rows/columns → `View` with
   flexbox; text → `Text`; lists → the project's list components;
   styles via `StyleSheet`, tokens only.
3. **Respect the architecture.** Components land in the project's
   bounded contexts; domain logic stays in pure models behind
   ports (per the Guide's structuring rules).
4. **Verify against the design.** Render/export and compare with
   the approved mockup side by side; run the project's gates
   (typecheck, lint, architecture check, tests) before calling it
   done.

## What this skill deliberately does NOT do

- No Stitch MCP: it cannot generate screens inside Google Stitch,
  upload designs to a Stitch project, or fetch Stitch screens. If a
  task truly needs Stitch itself, that runs in the user's own
  environment (Stitch web or an MCP-capable agent), and this skill
  then helps with Steps 1–3 and 5 around it.
- It does not override a project's DESIGN.md, brand, or the Guide's
  motion skill — it defers to all three.
