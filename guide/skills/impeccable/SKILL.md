---
name: impeccable
description: "Impeccable (pbakaus/impeccable) — o vocabulário de design para agentes de código: 24 comandos para dirigir (bolder, quieter, polish...), revisar (critique com nota, audit técnico P0–P3) e um detector determinístico de AI slop com 62 regras que roda no agente, na CLI e no CI. Usar ao construir, revisar ou refinar interfaces web dos projetos do responsável."
---

# Impeccable (registrado no Guide)

Skill de design do **Paul Bakaus** (`pbakaus/impeccable`). Dá ao agente
um **vocabulário** para o humano dirigir o design com palavras precisas
em vez de "deixa mais bonito", um **revisor** e um **detector de AI
slop** determinístico (62 regras, sem LLM e sem API key).

- Fonte: `github.com/pbakaus/impeccable`
- Docs: `impeccable.style/docs`
- Instalação: `npx impeccable install` (detecta a ferramenta do agente;
  no Claude Code também via `/plugin marketplace add pbakaus/impeccable`)
- Contexto por projeto: `/impeccable init` escreve `PRODUCT.md` (quem
  usa, pra quê, restrições); `/impeccable document` escreve `DESIGN.md`
  (o sistema visual existente). Todo comando posterior lê esses arquivos.

## Os 24 comandos

- **Dirigir:** `bolder` (amplifica design seguro demais), `quieter`
  (acalma o barulhento), `distill` (remove o que a página não precisa),
  `colorize`, `typeset` (fontes, hierarquia, tamanhos), `layout`
  (espaço e ritmo), `animate`, `delight` (personalidade), `overdrive`
  (efeitos avançados).
- **Revisar:** `critique` (revisão de UX com nota, contra heurísticas
  de usabilidade, ranqueando o que corrigir primeiro) e `audit`
  (relatório técnico: acessibilidade, performance, temas, responsivo —
  achados de P0 bloqueante a P3 polimento).
- **Finalizar:** `polish` (passe final antes de publicar), `harden`
  (erros, i18n, overflow, casos de borda), `clarify` (copy confusa),
  `adapt` (tamanhos de tela e dispositivos), `optimize` (performance
  de carga e renderização), `onboard` (primeiro uso e estados vazios).
- **Iterar ao vivo:** `live` (escolher elemento no navegador e trocar
  variantes no lugar), `generate` (variantes de um elemento nomeado).
- **Planejar/montar:** `shape` (UX antes do código), `init`,
  `document`, `extract` (padrões repetidos viram sistema de design).

## O detector de slop

Os vícios que ele caça são os defaults preguiçosos de agente: Inter
para tudo, gradiente roxo→azul, cards dentro de cards, texto cinza
sobre fundo colorido, tile de ícone arredondado acima de todo título,
padding apertado, hierarquia de títulos quebrada. Três jeitos de rodar:

1. **Hook no agente** — escaneia cada arquivo de UI editado e devolve
   os achados antes de o agente dar o trabalho por pronto.
2. **CLI/CI** — `npx impeccable detect <pasta|arquivo|URL>`; sai com
   código 2 quando há achados; `--sarif` integra com code scanning do
   GitHub; `--list-rules` lista as 62 regras. Regras que precisam da
   página renderizada (contraste, texto pequeno) rodam apontando pra
   URL.
3. **Extensão de Chrome** — overlay visual em qualquer página no ar.

Exceções conscientes: `npx impeccable ignores add-value <regra> <valor>
--reason "..."` ou comentário `impeccable-disable` no arquivo.

## Uso pela Muse

A Muse tem a adaptação operacional registrada localmente
(`impeccable`): ela usa o vocabulário e os passes de revisão no trabalho
web do responsável e pode rodar o detector pela CLI (`npx impeccable detect`)
sobre arquivos ou sobre a URL publicada quando uma auditoria for
pedida. Não é cópia congelada — o registro aponta pro upstream.
