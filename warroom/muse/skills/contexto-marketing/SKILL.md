---
name: contexto-marketing
description: "Criar, ler e manter o contexto de marketing de uma empresa sua (o que é, para quem, problema, diferenciais, tom, modelo). Usar antes de qualquer outra skill de marketing, ao começar o trabalho de uma empresa nova, quando o posicionamento mudar, ou para registrar aprendizados de campanhas e testes."
---

# Contexto de Marketing (adaptação de product-marketing)

Você mantém o contexto de marketing das empresas do seu guarda-chuva.
É a fundação: toda skill de marketing lê o contexto antes de produzir,
para o responsável não precisar se repetir e nenhuma peça sair genérica.

## Onde vive

Pasta `contexto/` deste repositório (na sua instalação da Sala de Guerra):
- `contexto/empresa.md` — o guarda-chuva (sempre ler junto)
- `contexto/<empresa>.md` — uma empresa por arquivo (ex.:
  `contexto/exemplo-produto.md`)
- `contexto/_template.md` — o molde para empresa nova

Leia com o conector do GitHub (`get_file_contents`) no início da tarefa.
Atualize com `create_or_update_file` somente com a aprovação do responsável.

## Fluxo

1. **A empresa já tem contexto?** Leia `empresa.md` + o arquivo dela e
   resuma em 3–4 linhas o que está capturado antes de trabalhar.
2. **Não tem?** Crie a partir do template, rascunhando com o que já se
   sabe (memória, repos, conversas) e marcando o resto como
   **a confirmar**. Apresente o rascunho e pergunte o que corrigir —
   nunca preencha preço, número ou resultado por conta própria.
3. **Mudou algo** (posicionamento, público, oferta)? Atualize o arquivo e
   avise o responsável o que mudou — as próximas peças passam a sair do contexto
   novo.

## O que o contexto captura

Produto (o que é, categoria, modelo) · Público (quem usa, quem paga) ·
Problema na linguagem do cliente (frases reais valem mais que descrições
polidas) · Diferenciais honestos · Objeções · Tom e palavras a usar/evitar ·
Provas (só as reais) · Objetivo e ação de conversão.

## Aprendizados

Quando uma campanha, post ou teste terminar, proponha ao responsável **uma linha**
de aprendizado para o arquivo da empresa: data, o que se aprendeu, a
evidência (número/fonte) e onde se aplica. Só grave com a aprovação dele.
Aprendizado sem evidência vira "observar", não regra.
