# Guia de Boas Práticas para Desenvolver com IA

Regras para desenvolver projetos com assistentes de código por IA (Claude Code e outros).

## 1. Organização — Issues, PRs e instruções do projeto

- Toda tarefa vira uma Issue no GitHub: correção, melhoria ou função nova.
- Trabalho via PRs para gerenciar os deploys.
- Mencionar a Issue na descrição do PR.
- Alimentar o arquivo `.md` do projeto (ex.: `AGENTS.md`) com essas instruções, para que qualquer agente, de qualquer modelo, siga o mesmo padrão.

## 2. Interface — Motion e polimento

- Usar a skill Design Motion Principles (cópia neste repo, em `skills/design-motion-principles/`).
- Instalação: `npx skills add MUSEAI (pasta `guide/`)`
- Toda interface do sistema tem: skeleton, lazy loading e animação suave de entrada, saída, carregamento e progresso em todos os elementos.

## 3. Qualidade — Observabilidade, lint e testes

- Observabilidade: Sentry, Datadog, NewRelic, OpenTelemetry.
- Qualidade e lint de código: contrato de arquitetura, Biome, Commitlint, Knip, Stryker.
- Testes unitários, de integração e end-to-end: Codecov, Playwright.

## 4. Além dos 3 prompts

- **Revisão humana:** nunca dar merge em código de IA sem ler. Arquitetura, documentação, testes e segurança continuam sendo responsabilidade de quem desenvolve.
- **Especificar antes de gerar:** escrever o que o sistema deve fazer antes de pedir o código, não depois.
- **Segurança:** varrer segredos e dependências; nada de credencial no código.
- **CI rodando tudo a cada PR,** não só testes locais.
- **Não deixar a IA construir além do pedido:** commits pequenos, escopo fechado.
- **Documentar decisões:** README e registro das decisões de arquitetura (ADRs).
- **Assinatura e proveniência:** assinar os artefatos e registrar a proveniência.
