---
name: taste-skill
description: "Taste Skill (Leonxlnx/taste-skill, skill design-taste-frontend) — faz agentes construírem sites de empresa profissionais (nível figma.com/x.ai) em vez de landing page genérica: copy simples, um sistema de design só, uma seção por tela, fotos reais, UI de produto real e um portão de verificação em navegador de verdade. Usar ao criar ou redesenhar site institucional/marketing nos projetos do responsável."
---

# Taste Skill (registrado no Guide)

Agent skill do **Leon Xlnx** (`Leonxlnx/taste-skill`, MIT, v2.5.1;
nome de instalação da skill: `design-taste-frontend`). Objetivo
declarado: o agente construir sites de empresa no nível de acabamento
de `figma.com` e `x.ai`, em vez de montar a landing page genérica de
sempre.

- Fonte: `github.com/Leonxlnx/taste-skill`
- Site: `tasteskill.dev`
- Instalação: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
  (também via plugin do Claude Code e do Codex)
- Requisitos dos scripts: Node 22+ e Chrome/Edge/Chromium instalado;
  ffmpeg opcional (WebP e corte mobile da foto do hero). Sem API keys.

## O método (como ela trabalha)

1. **Classificar o negócio** antes de qualquer markup: `software`,
   `gaming`, `tech`, `product`, `service` ou `place` — e planejar a
   página tela por tela.
2. **Sortear os tokens:** uma paleta feita pro ramo e um pareamento de
   fontes Google Fonts adequado ao tipo de página; e um layout de hero
   entre os da biblioteca (split, centred, product, photo, place,
   collage, editorial, word, film, statement, triptych).
3. **Um sistema só:** começa de `starter.html` + `system.css` — uma
   seção por tela no desktop, margens esquerda/direita iguais, barra
   de navegação fixa, rodapé de fechamento em uma tela.
4. **Conteúdo real:** páginas de software/tech mostram **UI de produto
   de verdade** (fragmentos HTML reescritos, diagramas) e ícones de
   marca reais; páginas de lugar/loja/serviço lideram com
   **fotografias reais** (arquivos abertos licenciados, com crédito
   numa linha expansível do rodapé — nunca legenda debaixo da foto) e
   tipografia.
5. **Efeito com dono:** shaders, cenas de scroll e 3D procedural só em
   páginas `software`/`tech`/`gaming` (com teto de contextos WebGL e
   fallback estático para celular e reduced motion). Toda página ganha
   entrada de hero e um ou dois "momentos"; negócio não técnico ganha
   só os momentos de foto/tipografia, zero WebGL.
6. **Portão de saída:** um checker e um finish gate verificam a página
   num navegador real antes da entrega.

## Regras de gosto que ela impõe

Copy simples e direta; um sistema de design por página (nada de
misturar linguagens); microinterações quietas; nada de placeholder
genérico onde caberia foto ou UI real; bordas alinhadas; hierarquia
tipográfica decidida, não default.

## Uso pela Muse

A Muse tem a adaptação operacional registrada localmente
(`taste-skill`): a disciplina acima vira checklist dela ao construir
sites institucionais do responsável (ex.: o futuro site da sua empresa). O pacote
completo (bibliotecas de paletas/layouts/fotos e os scripts) vive no
upstream e roda nas máquinas de desenvolvimento; não é cópia congelada
neste Guide.
