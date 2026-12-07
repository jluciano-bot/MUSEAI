---
name: modern-web-guidance
description: "Modern Web Guidance (Google Chrome) — guias oficiais de práticas atuais da web para agentes de código: antes de escrever ou revisar HTML, CSS ou JavaScript de cliente, consultar os guias via CLI para usar os recursos modernos da plataforma em vez de padrões legados. Usar em qualquer trabalho de site, página, formulário, layout, animação ou acessibilidade web dos projetos do responsável."
---

# Modern Web Guidance (registrado no Guide)

Conjunto de skills **oficial do Google Chrome**, mantido junto com os times
do Microsoft Edge, Mozilla Firefox e MDN. Ele coloca a expertise atual da
plataforma web — práticas recomendadas e dados de compatibilidade de
navegadores — dentro do agente de código, para o agente **consultar antes
de escrever** em vez de gerar código pelos padrões antigos que dominam os
dados de treino dos modelos.

- Fonte: `github.com/GoogleChrome/modern-web-guidance`
- Documentação: `developer.chrome.com/docs/modern-web-guidance`
- Cobertura: 100+ casos de uso reais em disciplinas como `html`, `css`,
  `forms`, `accessibility`, `performance`, `security`, `color` —
  layouts modernos, APIs nativas (Dialog, Popover, Details), formulários,
  animações, performance (INP) e acessibilidade.

## Fluxo de uso (o coração da skill)

1. **Buscar** — no INÍCIO da tarefa web, rodar a CLI com uma consulta
   curta em inglês, orientada a ação, de UMA capacidade ou padrão por vez
   (2–5 palavras):
   `npx -y modern-web-guidance@latest search "<consulta>"`
2. **Recuperar** — com os `id`s relevantes, trazer os guias completos: o
   guia do caso de uso **e** o guia da disciplina (ex.: `forms`,
   `accessibility`):
   `npx -y modern-web-guidance@latest retrieve "<id1,id2>"`
   Se a busca voltar vaga, `npx -y modern-web-guidance@latest list`
   lista os guias.
3. **Conferir** — antes de concluir, cruzar o código gerado/alterado com
   o que os guias mandam.
4. **Declarar** — na entrega, dizer em uma linha quais guias moldaram o
   trabalho, quando moldarem.

NÃO rodar `legacy-scan` para tarefa pontual: ele é só para auditoria
ampla de modernização de um codebase inteiro, quando pedida nesses
termos.

## Instalação nos agentes do responsável

- Genérico (recomendado, com atualização automática):
  `npx modern-web-guidance@latest install`
- Claude Code: `claude plugin marketplace add GoogleChrome/modern-web-guidance`
  e `claude plugin install modern-web-guidance@googlechrome`
- Codex: `codex plugin marketplace add GoogleChrome/modern-web-guidance`
- Gemini CLI: `gemini extensions install https://github.com/GoogleChrome/modern-web-guidance --auto-update`
- GitHub CLI: `gh skill install GoogleChrome/modern-web-guidance`
- Bob (IBM): segue o mesmo formato SKILL.md — copiar a pasta da skill
  para `~/.bob/skills/` (global) ou `.bob/skills/` (por projeto).

## Diferença para as outras skills deste Guide

Isto **não é uma cópia congelada**: a CLI chamada com `@latest` busca
sempre a orientação corrente, então **não precisa da verificação mensal**
que existe para a design-motion-principles. Este arquivo é o registro e o
roteiro de uso; a orientação em si vive no upstream.

## Uso pela Muse

A Muse tem a versão operacional adaptada desta skill registrada
localmente (`modern-web-guidance` nas custom skills dela): a CLI roda na
máquina dela (`npx` verificado em 22/11/2026) e ela consulta os guias
antes de construir ou editar sites e artefatos web do responsável — o formulário
do site do projeto, por exemplo, segue os guias `forms`,
`validate-input-after-interaction` e `accessible-error-announcement`.
