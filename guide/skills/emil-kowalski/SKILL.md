---
name: emil-kowalski
description: "Skills oficiais do Emil Kowalski (emilkowalski/skills) — craft de animação e design engineering para agentes de código: a sequência de decisão de movimento (se anima, propósito, ferramenta, propriedades, curva/duração, interrupção, saída), as regras duras de easing/duração/origem e a revisão de animações com barra alta. Usar ao construir ou revisar animações e polimento de interface nos projetos do responsável (web e React Native/Expo)."
---

# Emil Kowalski — skills (registrado no Guide)

Coleção oficial de skills do **Emil Kowalski**, design engineer
(ex-Vercel/Linear; criador do Sonner e do Vaul). Fonte primária da
filosofia que a skill `design-motion-principles` deste Guide já usa como
uma das três lentes (lá é destilação de terceiro, do Kyle Zantos; aqui é
o material do próprio Emil, mais amplo).

- Fonte: `github.com/emilkowalski/skills` (MIT; ~58 mil stars em
  22/11/2026)
- Site: `aiforui.dev/skills`
- Instalação: `npx skills@latest add emilkowalski/skills`

## As 15 skills

`emil-design-eng` (filosofia de design engineering e polimento),
`animate` (construir animação web), `animate-expo` (React Native/Expo),
`review-animations` (revisão com barra alta), `improve-animations`
(auditoria de codebase + planos), `find-animation-opportunities`,
`animation-performance`, `animation-vocabulary`, `pick-ui-library`,
`apple-design`, `mobile-native`, `prototype`, `break-ui`, `ask-sonner`,
`write-swift`.

## O núcleo (as 4 que servem aos projetos do responsável)

### A sequência de decisão (animate / animate-expo / emil-design-eng)

Antes de escrever qualquer animação, nesta ordem:

1. **Isso deve animar?** Pela frequência: 100+ vezes/dia (atalho de
   teclado, troca de aba) = **nunca**; dezenas/dia = quase imperceptível
   ou nada; ocasional (modal, drawer, toast) = padrão; raro/primeira
   vez = onde mora o delight. Ação iniciada por teclado nunca anima.
2. **Qual o propósito?** Nomear um: feedback, consistência espacial,
   indicação de estado, evitar uma mudança brusca, explicação, delight
   (só no raro). Sem propósito nomeável, não constrói.
3. **Ferramenta mais barata que resolve.** Web: transição CSS →
   `@starting-style` → animação CSS → WAAPI → Motion. Expo: Reanimated
   (nunca o `Animated` core), gestos em `useSharedValue` na UI thread,
   navegação e sheets pelas opções nativas do Expo Router.
4. **Propriedades:** só `transform` e `opacity` (rodam na GPU);
   **nunca `scale(0)`** — começa de `scale(0.9–0.97)` + `opacity: 0`;
   `transform-origin` no gatilho para popover/dropdown/tooltip (modal
   é exceção, fica centrado).
5. **Curva e duração:** entrada/saída = `ease-out`; movimento na tela =
   `ease-in-out`; **nunca `ease-in` em UI**; curvas fortes, não as
   embutidas: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`,
   `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`,
   `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`. Durações: botão
   100–160ms, tooltip/popover 125–200ms, dropdown 150–250ms, modal/
   drawer 200–500ms; **UI abaixo de 300ms**. Spring quando há gesto,
   arrasto ou interrupção (bounce 0.1–0.3, raro em UI; no Expo, springs
   do Reanimated com `duration` + `dampingRatio`).
6. **Interrupção e saída:** transições (não keyframes) para o que
   dispara rápido; sai pelo mesmo caminho que entrou; tempo assimétrico
   — fase deliberada lenta, resposta do sistema rápida.
7. **Acessibilidade junto, não depois:** `prefers-reduced-motion`
   (versão mais gentil, não zero) e hover só com
   `@media (hover: hover) and (pointer: fine)`.

### Revisão (review-animations)

Barra alta, padrão é apontar: os 10 padrões não negociáveis são a
sequência acima virada em critérios (movimento justificado, frequência,
easing responsivo, sub-300ms, origem correta, interrompível, só GPU,
acessibilidade, entra/sai assimétrico, coesão com a personalidade do
componente). Ordem de conserto preferida: **apagar** a animação →
reduzir → corrigir easing → corrigir origem → tornar interrompível →
mover pra GPU → assimetria → polimento → acessibilidade/coesão.

## Relação com o resto do Guide

- `design-motion-principles` continua valendo como lente de motion
  design (Emil × Jakub × Jhey) para construir/auditar componentes.
- Este registro é a fonte primária do Emil e cobre também o que a DMP
  não cobre: design engineering geral, Expo/React Native (app do projeto)
  e escolha de biblioteca de UI.
- Não é cópia congelada: o registro aponta pro upstream; a Muse tem a
  adaptação operacional registrada localmente (`emil-design-eng`).
