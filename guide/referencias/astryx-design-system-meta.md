# Astryx — sistema de design open source da Meta (referência)

Guardado a pedido do fundador em 25/11/2026.
Fonte: post "Top 5 do GitHub" do @inema.tds no Instagram (24/11/2026) → verificado pela Muse direto no GitHub em 25/11/2026 (os números do post conferem).

## O que é

- Sistema de design open source da Meta, licença MIT: github.com/meta/astryx (repo criado em 09/01/2026; anúncio público em 18/06/2026). Documentação: astryx.atmeta.com.
- Cresceu por 8 anos dentro da Meta antes de abrir o código; é o sistema de design mais usado da empresa, rodando em mais de 13 mil apps internos.
- Mais de 150 componentes acessíveis prontos, temas de marca (7 temas prontos: neutral, butter, chocolate, matcha, stone, gothic, y2k), modo escuro, templates de página e uma CLI própria, tudo como um sistema só.
- Construído sobre React 19+ e StyleX (TypeScript). Estrelas no GitHub: 33 mil+ em 25/11/2026, entre os repos em alta da semana.
- **Status: beta** (linha 0.7.x, releases frequentes). A API ainda pode mudar; se for usar, fixar a versão dos pacotes `@astryxdesign/*` e alinhar todos na mesma versão.

## Como se usa

```
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

- Sem lock-in de estilo: os estilos são escritos em StyleX por dentro, mas quem usa pode sobrescrever com `className` (Tailwind, CSS modules ou CSS comum). Tema é só um conjunto de variáveis CSS — muda a cara sem forkar componente.
- Internos abertos: os blocos dos componentes são exportados direto pra compor em qualquer nível; com o comando `swizzle`, o código-fonte de um componente é ejetado pro projeto e vira seu.
- Gráficos (`@astryxdesign/charts`, `@astryxdesign/vega`) ainda só em `@canary`, sem release estável.

## O diferencial: feito pra pessoas e agentes

- A proposta central é que a API, a documentação e a CLI foram desenhadas juntas pra uma pessoa e um assistente de IA construírem do mesmo jeito, a partir da mesma referência.
- O `init` da CLI grava o guia de uso do Astryx no `AGENTS.md`/`CLAUDE.md` do projeto — o mesmo padrão de trabalho do seu Guide (conhecimento reutilizável registrado uma vez, agente lê antes de construir).
- Combina com a tese do fundador de que daqui pra frente se constrói também para agentes: aqui é um sistema de design grande já nascendo nesse formato.

## Aplicação possível (o fundador)

- **Sites em React**: site do projeto e site da sua empresa, se um dia saírem do HTML estático pra React — componentes, temas e acessibilidade prontos em vez de desenhar tudo do zero.
- **NÃO serve direto pro app do projeto**: o app é React Native/Expo e o Astryx é React pra web.
- Qualquer uso segue as regras dele: nasce em rascunho, preview pro fundador aprovar, só publica com o OK dele; copy do site alinhada com o que o produto realmente faz.
- Nada instalado nem adotado por enquanto — isto é referência guardada pra quando fizer sentido.
