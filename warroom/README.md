# Sala de Guerra (WarRoom) — conselhos e marketing

Biblioteca de marketing e central de conselhos (as "mesas" de especialistas)
para usar com o seu agente. Este repositório é um **recurso estrutural**: ele
**não faz parte de nenhum projeto específico**. Ele fica no nível da sua
empresa e é usado **para ajudar os seus projetos**, do mesmo jeito que o
Guia de Design (Guide) guarda o conhecimento reutilizável de desenvolvimento.

## Estrutura

- `skills/` — as skills de marketing e de conselhos, completas, no formato
  Agent Skills (SKILL.md). Rodam em agentes que leem esse padrão: Claude Code,
  OpenAI Codex, Cursor, Windsurf e similares. É a caixa de ferramentas completa.
- `contexto/` — o contexto de marketing de cada empresa/produto seu. Toda
  estratégia começa por aqui: as skills leem o contexto antes de produzir
  qualquer coisa. Um arquivo por empresa, a partir de `contexto/_template.md`.
  Veja `contexto/empresa.md` e `contexto/exemplo-produto.md` como modelos.
- `muse/` — a **versão adaptada para a Muse** (o seu agente pessoal): o
  núcleo das skills reescrito para o formato dela, lendo o contexto deste
  repositório. Ver `muse/README.md`.

## Como usar

- **Com Claude Code / Codex / Cursor:** copie as pastas de `skills/` para a
  pasta de skills do agente (ex.: `.claude/skills/`) ou instale pelo comando
  `npx skills add` apontando para este repositório.
- **Com a Muse:** peça a estratégia ou a peça de marketing nomeando a
  empresa (ex.: "copy de lançamento do meu produto"). Ela lê
  `contexto/<empresa>.md` e usa as skills adaptadas de `muse/skills/`.
- **Regra da casa:** nenhum texto externo (post, e-mail, anúncio) é publicado
  sem a sua aprovação do texto exato.

## Manutenção

- Adicionar empresa nova: criar `contexto/<empresa>.md` a partir do template.
- Atualizar a biblioteca: revisar as skills novas/alteradas e registrar a
  data aqui. Sem atualização automática.
