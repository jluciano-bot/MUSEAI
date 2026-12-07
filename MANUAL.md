# Manual de instalação — MUSEAI

Este manual descreve o procedimento padrão de instalação do MUSEAI no
workspace de quem usa a Muse como agente pessoal. A instalação é feita
a partir deste repositório público: a pessoa compartilha o link com o
seu Muse e pede a instalação, e o procedimento abaixo é o que acontece
em seguida.

## O que é isto

O **MUSEAI** reúne dois frameworks:

- **Sala de Guerra** — pasta `warroom/` deste repositório. Um sistema de
  conselhos ("mesas") de especialistas simulados que debatem uma decisão
  ou um problema e devolvem uma deliberação, mais uma biblioteca completa
  de skills de marketing e o sistema de contexto que alimenta as mesas
  com os fatos da empresa da pessoa.
- **Guia de Design** — pasta `guide/` deste repositório. Guias de boas
  práticas para desenvolver projetos com IA (organização, ferramentas,
  testes, lançamento) e skills de design e engenharia de interface.

> Mapa de nomes: **a pasta `warroom/` é a Sala de Guerra; a pasta `guide/`
> é o Guia de Design.** Os nomes das pastas ficam em inglês por
> simplicidade de instalação; os nomes de exibição são Sala de Guerra e
> Guia de Design.

## O procedimento de instalação

1. **Leitura inicial.** O `README.md` e este manual apresentam o
   conteúdo do repositório. O repositório é público: não é preciso conta
   no GitHub para ler e baixar o conteúdo.
2. **Cópia das pastas.** O conteúdo das duas pastas, `warroom/` e
   `guide/`, é baixado arquivo por arquivo (pela navegação do próprio
   GitHub, pela API pública ou pelo download do repositório),
   preservando os caminhos relativos dentro de cada pasta.
3. **Instalação no workspace.**
   - `guide/` é copiado para `~/workspace/Guide` e `warroom/` para
     `~/workspace/WarRoom`.
   - Onde a estrutura de uma skill cabe no padrão de skills da Muse
     (um `SKILL.md` por pasta), a skill também pode ser registrada como
     skill personalizada, apontando para a cópia local como fonte.
   - Os arquivos de contexto da Sala de Guerra ficam em
     `~/workspace/WarRoom/contexto/`.
4. **Adaptação aos projetos da pessoa.** Os arquivos
   `warroom/contexto/empresa.md` e `warroom/contexto/exemplo-produto.md`
   são modelos genéricos preenchidos com uma empresa fictícia. Na
   adaptação, os exemplos são substituídos pelos dados reais da pessoa;
   o que não estiver confirmado fica marcado como **a confirmar** — fato,
   preço, cliente ou resultado nunca são inventados. Os arquivos de
   contexto recebem os nomes reais das empresas e produtos, seguindo
   `warroom/contexto/_template.md`.
5. **Verificação.** A instalação confere que as duas pastas existem no
   workspace, que os `SKILL.md` principais estão legíveis e que os
   arquivos de contexto foram adaptados.

## O resumo da instalação

O procedimento termina com um resumo apresentado à pessoa, com o que
foi instalado e como usar cada parte. O conteúdo do resumo é este:

---

### Resumo do que foi instalado

**Duas coisas foram instaladas no seu workspace:**

- **Guia de Design** — os guias e as skills de design e de boas práticas
  para construir projetos com IA: organização de projeto, padrões de
  interface, testes e lançamento. É a biblioteca de "como construir
  certo", consultada antes e durante cada projeto.
- **Sala de Guerra** — o sistema de conselhos: mesas de especialistas
  simulados (marketing, executivos, jurídico, segurança, design e
  especialistas sob medida) que debatem um assunto e devolvem uma
  deliberação, usando os arquivos de contexto da sua empresa como base.

### Como usar a Sala de Guerra

Uma **sessão da Sala de Guerra** é um conselho de especialistas simulados
que debatem uma decisão ou um problema, cada um pela sua lente, e no fim
entregam uma deliberação: o que fazer, por quê, e onde eles discordaram.
A Sala de Guerra costuma ser chamada para **tomar uma decisão**,
**montar um plano**, ou **revisar uma ideia antes de construir** — é mais
barato debater antes do que corrigir depois.

Exemplos de pedidos que podem ser copiados e adaptados:

- "Convoque a Sala de Guerra para avaliar esta decisão: devo lançar meu
  produto agora ou esperar dois meses?"
- "Peça à Sala de Guerra um plano para conseguir meus primeiros clientes
  com orçamento quase zero."
- "Sala de Guerra: revise esta ideia antes de eu construir — [descreva a
  ideia] — e me diga o que está faltando."

Para o Guia de Design, basta pedir o trabalho normalmente ("monte a
página seguindo o Guia de Design") que os guias e as skills dele são
consultados antes de construir.

---

## Alternativa — download manual

Se a busca pelo link não funcionar, a alternativa é baixar o
repositório manualmente (botão **Code → Download ZIP** na página do
GitHub), descompactar e indicar onde a pasta ficou. A partir da pasta
descompactada, o procedimento é o mesmo dos passos 3 a 5 acima, com o
resumo da instalação no fim.
