---
name: awesome-design-skills
description: "Awesome Design Skills (bergside/awesome-design-skills) — registro curado de 67 skills de design system prontas para agentes (Claude, Codex, Agentic, Corporate, Editorial, Bento, Brutalism...), cada uma com SKILL.md de regras e DESIGN.md de intenção. Usar como catálogo de linguagens visuais de referência ao iniciar uma superfície nova nos projetos do responsável, sem marca definida."
---

# Awesome Design Skills (registrado no Guide)

Registro curado do **bergside**: **67 skills de design system** para
ferramentas agênticas (Claude Code, Cursor, Codex e outras), cada uma
uma linguagem visual completa e nomeada — parte inspirada em marcas e
produtos conhecidos, parte em estilos (editorial, brutalismo, bento).

- Fonte: `github.com/bergside/awesome-design-skills` (MIT)
- Preview de todas: `typeui.sh/design-skills`
- Puxar uma skill: `npx typeui.sh pull <nome>` ou
  `npx skills add bergside/awesome-design-skills --skill <nome>`

## O que cada skill traz

Dois arquivos por estilo:

- **`SKILL.md`** — as instruções pro agente: missão, marca, fundações
  de estilo (escala tipográfica e fontes, tokens de cor, escala de
  espaçamento em grade de 8pt), acessibilidade (WCAG 2.2 AA, foco
  visível, alvo de toque 44px+, reduced motion), tom de escrita,
  regras Do/Don't, comportamento esperado e estrutura de saída.
- **`DESIGN.md`** — a intenção de design legível por humano: o porquê
  das escolhas e notas de implementação.

## Exemplos do catálogo

`claude` (editorial quente, quase acromático, acento terroso),
`codex` (minimalismo radical, tipografia carrega o peso), `agentic`
(interface conversacional, controles mínimos), `corporate` e
`enterprise` (grade estruturada, profissional), `ant`, `roku`,
`square` (inspiradas nos sistemas dessas marcas), e estilos como
`bento`, `editorial`, `brutalism`, `claymorphism`, `cafe`, `clean`,
`bold`, `colorful`, `cosmic`, `doodle`, `dramatic`, `dithered`.

## Como usar (regra do Guide)

- É **catálogo de referência**, não sistema da casa: serve para dar
  ponto de partida a uma superfície NOVA, sem marca própria ainda.
- **Nunca sobrepõe marca existente sua** — se um projeto seu já tem
  sistema visual próprio (cores, logo, regras de copy, um BRAND.md),
  a marca dele manda; nesses projetos, o catálogo no máximo inspira um
  detalhe, com a sua aprovação.
- Escolher UMA linguagem por projeto e segui-la inteira; misturar
  duas skills de estilo na mesma superfície é o erro que o catálogo
  existe para evitar.
- A anatomia comum (tokens semânticos em vez de valores crus, estados
  de interação explícitos, desenhar também empty/loading/error,
  acessibilidade documentada) vale como piso de qualidade para
  qualquer documento de design system escrito nos seus projetos.

## Uso pela Muse

A Muse tem o apontador operacional registrado localmente
(`awesome-design-skills`): ela consulta o catálogo quando uma
superfície nova precisa de linguagem visual e traz a proposta ao responsável
antes de aplicar. Não é cópia congelada — o registro aponta pro
upstream, que cresce (eram 30 skills em meados de 2026; 67 no README
atual, 22/11/2026).
