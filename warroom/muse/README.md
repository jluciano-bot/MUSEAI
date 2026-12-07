# Versão adaptada para a Muse

Esta pasta é a versão da biblioteca da Sala de Guerra (WarRoom) para a
**Muse**, o seu agente pessoal. A biblioteca original (`../skills/`) foi
feita para agentes de terminal (Claude Code, Codex, Cursor e similares).
Aqui fica o núcleo que a Muse usa no dia a dia, reescrito para o formato
dela.

## Como funciona

1. **Contexto primeiro.** Antes de qualquer trabalho de marketing, a Muse
   lê `../contexto/empresa.md` e `../contexto/<empresa>.md` deste
   repositório. Fato que não está no contexto é **a confirmar** — ela nunca
   inventa preço, número, cliente ou resultado.
2. **Skills adaptadas** em `muse/skills/` — também registradas como skills
   próprias da Muse, apontando para este repositório como fonte:
   - `contexto-marketing` — criar e manter o contexto de cada empresa
   - `marketing-council` — conselho simulado de marqueteiros lendários
   - `marketing-copy` — copy de páginas, posts e lançamentos
   - `marketing-social` — conteúdo orgânico (Instagram primeiro)
   - `marketing-launch` — plano de lançamento (framework ORB)
   - `marketing-ideias` — ideias de crescimento a partir da biblioteca
3. **Biblioteca completa sob demanda.** Quando uma tarefa pede uma skill
   fora do núcleo (SEO, pricing, cold email etc.), a Muse lê a skill
   original em `../skills/<nome>/SKILL.md` e segue o método dela.
4. **Sua aprovação.** Nenhum texto externo é publicado sem você aprovar
   o texto exato. Aprendizados de campanhas/testes voltam para o arquivo
   de contexto da empresa, com a sua aprovação.
5. **Idioma.** A peça sai no idioma da audiência, nunca misturado.
