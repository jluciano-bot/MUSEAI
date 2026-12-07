# Três sites de design pra vibe coding — Particles, OriginKit e DaisyUI (referência)

Preparado pela Muse em 25/11/2026, a partir do reel do @kevin.snippet ("3 Websites That Changed My Life as a Vibe Coder", 29/08/2026) que o fundador mandou no mesmo dia. No reel, os links só chegam por DM pra quem comenta "vibe"; a Muse achou e verificou os três endereços direto nas fontes. o fundador aprovou guardar no Guide em 25/11/2026.

## 1. Particles, do Casberry — fundos animados de partículas

- Endereço: particles.casberry.in
- Playground de partículas 3D/WebGL no navegador: monta fundos animados, ajusta cor, velocidade, densidade e formato, e exporta pra usar no site (Vanilla JS, React ou Three.js) ou baixa como wallpaper.
- Pelas demonstrações públicas, é grátis.
- É o mesmo espírito do globo neural em canvas do herói do site da sua empresa: efeito visual pontual, sem mudar a estrutura do site.

## 2. OriginKit — componentes animados prontos

- Endereço: originkit.dev
- Biblioteca gratuita (em beta) de componentes animados pra copiar e colar: efeitos de texto e de fundo como Pixel Drift, Black Hole, túnel de partículas, texto magnético e outros (45+ componentes segundo os catálogos públicos).
- Funciona com Framer e tem servidor MCP próprio (mcp.originkit.dev), dá pra plugar em agente.
- Serve pros sites como estão hoje: componente isolado, sem trocar a base.

## 3. DaisyUI — componentes pro Tailwind CSS

- Endereço: daisyui.com
- A biblioteca de componentes mais popular pro Tailwind CSS: plugin open source (MIT), versão 5, 68 componentes e temas prontos, umas 42 mil estrelas no GitHub.
- Instalação: `npm i -D daisyui@latest` e `@plugin "daisyui"` no CSS.
- Ótima, mas pede o site montado em Tailwind — hoje nem o site do projeto nem o da sua empresa usam Tailwind (são HTML/CSS próprios), então adotar seria uma troca de base, não um encaixe pontual.

## Aplicação possível (o fundador)

- Particles e OriginKit: encaixe direto nos sites atuais, efeito visual isolado, sempre em rascunho com preview e publicação só com o OK dele.
- DaisyUI: só entra se um dia um site for reconstruído em Tailwind.
- Nada instalado nem adotado — referência guardada pra consulta, igual às outras do Guide (GetLayers, Astryx).
