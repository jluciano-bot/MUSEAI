# Guia de Estruturação de Projetos — do início à vida toda

Este guia destila os princípios de cinco livros para estruturar um projeto de software antes de escrever código e mantê-lo saudável durante toda a sua vida. Não é o texto dos livros — para o detalhe, leia o livro.

## Quando usar

- **Projeto novo:** antes de escrever a primeira linha de código.
- **Projeto existente:** revisão de estrutura, novo módulo, nova integração, refatoração grande.
- **Toda PR que muda estrutura:** aplique o checklist da seção 4.
- **Não use** para decidir regra de negócio, preço, prazo ou time — isto é sobre a estrutura do software.

## As 5 fontes — o que cada livro entrega

| Livro | Ideia central | Use para |
|---|---|---|
| Arquitetura Limpa — Robert C. Martin | A dependência aponta para dentro; regras de negócio não conhecem frameworks | Organizar camadas e fronteiras |
| A Philosophy of Software Design — John Ousterhout | Complexidade é o inimigo; o custo de um sistema é o custo de mudá-lo | Decidir o tamanho e o formato dos módulos |
| Domain-Driven Design — Eric Evans | O código espelha o domínio, com uma linguagem única e contextos delimitados | Modelar o problema antes do código |
| Fundamentos da Arquitetura de Software — Richards e Ford | Arquitetura é trade-off: escolha características, meça com fitness functions, registre em ADRs | Escolher o estilo e provar que ele se mantém |
| O Programador Pragmático — Hunt e Thomas | DRY, ortogonalidade, automação e conserto contínuo | Disciplina diária que impede o apodrecimento |

## 1. Fase 0 — antes de escrever código

Faça nesta ordem. Nenhum item é opcional num projeto novo.

1. **O problema numa frase.** Se não couber numa frase, o escopo ainda não está claro. Escreva também o que o projeto **não** faz (escopo fechado desde o dia 1).
2. **Linguagem ubíqua (DDD).** Liste os termos do domínio com uma definição cada (ex.: o que é um "artefato", uma "chave", uma "política" no seu projeto). O mesmo termo não pode significar duas coisas. Use esses termos no código, nas Issues e na documentação — sem sinônimos.
3. **Contextos delimitados (DDD).** Divida o domínio em contextos (ex.: identidade, assinatura, política, verificação). Cada contexto tem seu modelo e sua linguagem. Entre contextos, a comunicação passa por uma fronteira explícita (uma API, um evento, um adaptador) — nunca por acesso direto às entranhas do outro. Se dois contextos precisam compartilhar tudo, eles são um só.
4. **Escolha o estilo arquitetural com trade-offs explícitos (Richards e Ford).** Liste as características que importam (ex.: segurança, testabilidade, facilidade de mudança, desempenho) e escolha o estilo que serve a elas — monolito modular, camadas, microsserviços, eventos. Registre a escolha e o motivo num ADR (seção 3). "Porque todo mundo usa" não é motivo.
5. **Desenhe as fronteiras (Arquitetura Limpa).** Regra da dependência: o código de dentro (regras de negócio, entidades, casos de uso) **não conhece** o código de fora (frameworks, banco de dados, APIs, UI). A dependência aponta para dentro. Banco, rede e framework ficam atrás de interfaces (ports/adapters). Se trocar o banco exige mudar a regra de negócio, a fronteira está errada.
6. **Layout do repositório.** Espelhe os contextos e as camadas na estrutura de pastas. Um estranho deve entender o que o projeto faz lendo a árvore de pastas. Arquivos que ninguém explica para que servem vão para `archive/` com versão no nome — nunca são apagados sem registro.
7. **Gates de qualidade desde o dia 1.** Issues para toda tarefa, trabalho via PR, CI rodando testes e lint a cada PR. Sem eles, a estrutura apodrece em silêncio.
8. **Primeiro corte fino (O Programador Pragmático).** Antes do sistema inteiro, faça um "tracer bullet": um caminho mínimo de ponta a ponta funcionando (ex.: uma decisão de política simulada, do início ao fim). Prova que as peças se encaixam antes de investir nelas.

## 2. Regras de estrutura — valem o projeto todo

- **Regra da dependência (Martin).** Nada de dentro depende de nada de fora. Teste: consigo rodar as regras de negócio sem banco, sem rede e sem framework? Se não, há dependência vazando.
- **Módulos profundos, interfaces estreitas (Ousterhout).** Um módulo bom faz muito por trás de uma interface pequena. O contrário — módulo raso, que faz pouco mas exige muito de quem chama — é o sinal de que a complexidade vazou para fora. Se uma função precisa de 8 parâmetros, a interface está errada.
- **Esconda informação (Ousterhout).** Cada módulo esconde um segredo (um formato, um algoritmo, uma decisão). Quem usa o módulo não precisa saber o segredo. Informação que vaza vira dependência.
- **Defina os erros para fora da existência (Ousterhout).** Prefira desenhar o problema de modo que a classe de erro não possa acontecer a tratar o erro depois. Ex.: um tipo que só aceita valores válidos elimina uma validação inteira.
- **DRY — não se repita (Pragmatic).** Todo conhecimento tem uma única representação. Duplicação não é só código copiado: é a mesma regra em dois lugares. Quando a regra mudar, os dois lugares divergem.
- **Ortogonalidade (Pragmatic).** Mudar uma coisa não deve quebrar outra sem relação. Se duas partes mudam sempre juntas, elas são uma só parte.
- **Fitness functions (Richards e Ford).** Para cada característica importante, tenha um teste automático que a protege (ex.: "nenhum módulo de negócio importa pacote de banco", "o tempo de build não passa de X", "a cobertura dos casos de uso não cai"). Arquitetura sem teste automático é intenção, não garantia.

## 3. Vida do projeto — evoluir sem apodrecer

- **Programação estratégica vs. tática (Ousterhout).** Tática: resolver o ticket de hoje do jeito mais rápido. Estratégica: gastar um pouco mais agora para o próximo ticket ser mais barato. Um projeto sobrevive de estratégica; um projeto que só faz tática acumula complexidade até travar. A regra prática: todo ticket pode incluir uma pequena melhoria estrutural no caminho — não é "refatoração depois", é parte do trabalho.
- **Janelas quebradas (Pragmatic).** Desordem tolerada vira desordem aceita. Um TODO abandonado, um teste pulado, um atalho sem registro — conserte na hora ou registre como Issue com dono e prazo. Nunca deixe sem os dois.
- **Refatoração contínua, nunca "a grande reescrita".** Reescrever do zero é quase sempre o erro mais caro: perde-se o conhecimento embutido no código velho. Mude por dentro, em passos pequenos, com testes verdes a cada passo.
- **ADRs — registre as decisões (Richards e Ford).** Toda decisão arquitetural vira um registro curto: contexto, decisão, consequências, alternativas rejeitadas e por quê. Daqui a um ano, alguém vai perguntar "por que fizemos assim?" — a resposta tem que estar escrita.
- **Testes são a rede de segurança da estrutura.** Sem testes, ninguém refatora — e sem refatoração, a estrutura congela e apodrece. Teste que falha bloqueia o passo.
- **Revisão a cada 3 meses.** Rode o checklist da seção 4. Estrutura não se mantém sozinha.

## 4. Checklists

### Início de projeto (antes do primeiro commit de código)

- [ ] Problema escrito numa frase + o que o projeto não faz
- [ ] Linguagem ubíqua listada (termos + definições)
- [ ] Contextos delimitados desenhados, com fronteiras explícitas
- [ ] Estilo arquitetural escolhido com trade-offs + ADR escrito
- [ ] Fronteiras desenhadas (regra da dependência respeitada)
- [ ] Layout do repositório espelhando contextos e camadas
- [ ] Issues/PRs/CI ativos desde o dia 1
- [ ] Tracer bullet funcionando de ponta a ponta

### Toda PR que muda estrutura

- [ ] A mudança respeita a regra da dependência? (nada de dentro importando coisa de fora)
- [ ] Alguma interface ficou mais larga? (mais parâmetros, mais métodos expostos — justifique)
- [ ] Algum termo novo do domínio? (entra na linguagem ubíqua)
- [ ] Decisão arquitetural nova? (escreva o ADR na mesma PR)
- [ ] Testes passam? Lint passa? CI verde?
- [ ] Documentação e mapas atualizados na mesma PR

### Revisão trimestral

- [ ] Rode o lint e os testes; anote o que quebrou ou quase quebrou
- [ ] Procure duplicação (mesma regra em dois lugares) e módulos rasos
- [ ] Liste as "janelas quebradas" acumuladas e transforme em Issues
- [ ] Releia os ADRs: algum trade-off mudou? Alguma decisão venceu?
- [ ] O layout do repositório ainda conta a história do projeto?

## 5. Anti-padrões — não faça

- **Big ball of mud:** tudo depende de tudo, sem camadas nem fronteiras. É o destino padrão de projeto sem Fase 0.
- **Dependência invertida:** regra de negócio importando framework, banco ou SDK. O teste disso é simples: trocar o banco deveria ser chato, não impossível.
- **Módulo raso:** interface enorme para pouca funcionalidade — a complexidade mora em quem chama.
- **Linguagem dividida:** o mesmo termo com dois significados, ou dois termos para a mesma coisa. Vira bug de comunicação antes de virar bug de código.
- **Arquitetura por imitação:** copiar o estilo de outro projeto sem listar as características que importam aqui.
- **"Depois eu refatoro":** sem Issue, sem dono e sem prazo, "depois" é "nunca".

## Limites deste guia

- Os princípios são destilados dos livros; os exemplos e as palavras são deste guia.
- Nenhum princípio substitui o julgamento do caso concreto — liste os trade-offs e registre a decisão.
- Este guia não escreve código: ele diz onde cada coisa mora e o que não pode vazar de um lugar para o outro.
