# Guia de Testes e Lançamento de App de Saúde — do protótipo ao piloto

Este guia fixa a ordem certa para testar e lançar um app de saúde que lê dados de prontuário (ex.: MyChart/Epic via SMART on FHIR). Ele existe por um motivo simples: a vontade de "testar com dados reais logo" é o atalho mais perigoso que existe em software de saúde. Dado de paciente de verdade só entra na última etapa, depois que todas as anteriores estiverem provadas. Se uma etapa for pulada, o teste seguinte não vale — e o risco não é teórico: é vazamento de dado de saúde, rejeição nas lojas e bloqueio pela Epic.

## Quando usar

- **Antes de qualquer teste com integração de saúde** (Epic, outro EHR, plano de saúde, farmácia).
- **Toda vez que alguém propuser "testa com o meu dado mesmo"** — a resposta está na seção 3.
- **Antes de marcar o app como pronto para produção** na Epic e antes de submeter às lojas.
- **Não use** para decidir preço, prazo ou escopo de produto — isto é sobre a ordem segura de testar e lançar.

## 1. A regra de ouro

**Nenhuma etapa começa antes da anterior estar "pronta" — e "pronta" tem definição escrita neste guia (o critério de saída de cada etapa).**

Corolários que não têm exceção:

- **Dado fictício até a etapa 6.** Nem o dado do próprio dono do projeto entra antes. "É o meu dado, eu autorizo" não substitui as etapas: o problema não é a autorização, é que app não testado vaza, grava onde não deve e mistura dado real com ambiente de teste.
- **O app nunca vê nem guarda a senha do portal do paciente.** O login acontece na página do próprio hospital (fluxo SMART App Launch); o app recebe um token, não a senha.
- **O app não guarda dado de saúde.** Ele lê, organiza e mostra. O que precisa persistir no aparelho é só o token — no armazenamento seguro do sistema (Keychain no iOS, Keystore no Android), nunca em arquivo comum, nunca em log.
- **Mínimo necessário.** O app pede e lê só os tipos de dado de que a função precisa (princípio do *minimum necessary* da HIPAA, adotado aqui como regra de desenho, mesmo quando a lei não se aplica diretamente ao app).

## 2. As seis etapas

| # | Etapa | Com o quê se testa | Saída (resumo) |
|---|---|---|---|
| 1 | Protótipo | Dados fictícios escritos à mão | Fluxo completo navegável, sem rede |
| 2 | Sandbox da Epic | Pacientes fictícios da Epic | Login SMART + leitura FHIR funcionando no ambiente de teste |
| 3 | Revisão de segurança | Checklist OWASP MASVS + checklist do projeto | Nenhum item crítico aberto |
| 4 | Habilitação em produção (Epic) | App revisado pela Epic | App "Ready for Production" e habilitado por organização |
| 5 | Regras das lojas | Builds de loja | Apple e Google aprovados |
| 6 | Piloto | Grupo pequeno real, com consentimento | Uso real monitorado, com saída de emergência |

---

### Etapa 1 — Protótipo com dados fictícios

**Objetivo:** provar telas, navegação e linguagem com zero risco.

- [ ] Todos os dados da interface são inventados (paciente fictício com nome inventado, exames inventados).
- [ ] Nenhuma chamada de rede para sistema de saúde.
- [ ] Nenhum campo onde alguém digite senha de portal "só para testar".
- [ ] O fluxo inteiro (login do app → escolher pessoa → conectar → ver dados) é navegável de ponta a ponta.

**Pronto quando:** uma pessoa de fora usa o protótipo e entende o app, sem ninguém ter tocado em dado real.

**Sinal vermelho:** qualquer dado real colado em fixture, screenshot de prontuário dentro do repositório, ou "só desta vez" — pare e volte para dado fictício.

### Etapa 2 — Sandbox da Epic com pacientes de teste

**Objetivo:** provar a integração de verdade (login e leitura) sem encostar em paciente real. A Epic mantém um sandbox público (fhir.epic.com) com pacientes sintéticos feitos exatamente para isso.

- [ ] App registrado no fhir.epic.com como **cliente público** (app de celular não consegue guardar segredo — qualquer "segredo" embutido no app pode ser extraído; a proteção é o PKCE).
- [ ] Fluxo **SMART App Launch standalone** (o paciente abre o app, faz login na página do hospital, autoriza os escopos) com **Authorization Code + PKCE (S256)** — exigência do SMART App Launch 2.x para apps públicos.
- [ ] Escopos mínimos e somente leitura (`patient/*.read` apenas dos recursos que o app realmente mostra).
- [ ] Testar com os **pacientes de teste da Epic** no sandbox (ex.: o login de teste do MyChart do sandbox), nunca com credencial real.
- [ ] Token de acesso e de atualização guardados **somente** no armazenamento seguro do aparelho (Keychain/Keystore); token fora de log, fora de banco comum, fora de backup.
- [ ] Testar os casos chatos: paciente sem um tipo de recurso (sandbox tem paciente com recursos faltando — retorno vazio não é bug), token expirado, autorização negada, revogação.
- [ ] Usar o **client ID de não-produção** (sandbox). O client ID de produção fica inerte até uma organização real habilitar o app — não "testar o de produção para ver se funciona".

**Pronto quando:** o ciclo completo login → autorização → leitura dos recursos → revogar acesso funciona repetidamente contra o sandbox, com os pacientes fictícios da Epic.

**Sinais vermelhos:** credencial real de MyChart usada em ambiente de teste; token aparecendo em log ou em código; client secret embutido no app; escopo de escrita pedido "para depois".

### Etapa 3 — Revisão de segurança antes de qualquer dado real

**Objetivo:** antes de o app merecer dado real, ele passa por uma revisão de segurança explícita. A referência é o **OWASP MASVS** (o padrão da indústria para segurança de app móvel), perfil reforçado: a própria OWASP coloca apps de saúde no perfil avançado (MAS-L2) somado ao perfil de privacidade (MAS-P).

Checklist mínimo (um item por grupo do MASVS, traduzido para o nosso caso):

- [ ] **STORAGE** — Nada de dado de saúde persistido; tokens só no Keychain/Keystore; nada sensível em backup automático nem em área compartilhada do aparelho.
- [ ] **CRYPTO** — Criptografia atual e bem aplicada; nenhuma chave ou segredo embutido no código.
- [ ] **AUTH** — Autenticação pelo fluxo SMART/OAuth 2.0 com PKCE; autenticação local (biometria/PIN) feita do jeito da plataforma; operação sensível (ex.: revogar acesso, gerar link de agente) pede confirmação reforçada.
- [ ] **NETWORK** — Tudo por TLS; nenhum endpoint em texto puro.
- [ ] **PLATFORM** — Deep links e retornos do navegador validados (o redirect do login não pode ser sequestrado por outro app); WebView sem acesso desnecessário.
- [ ] **CODE** — Dependências atualizadas e inventariadas; varredura de segredos no repositório (ex.: gitleaks) verde; nenhum dado de saúde em log, crash report ou ferramenta de analytics.
- [ ] **RESILIENCE** — (Reforço do perfil de saúde) proteções básicas contra adulteração do app.
- [ ] **PRIVACY** — O app pede só o necessário, diz claramente o que acessa, e o usuário controla e revoga o acesso.
- [ ] **Checklist de go-live do próprio projeto** (o documento de segurança do projeto) 100% marcado — sem item "depois a gente vê".
- [ ] Revisão feita por alguém que **não** escreveu o código naquela semana (pode ser o agente, em sessão separada e com o checklist na mão — mas registrada, item a item).

**Pronto quando:** todos os itens acima estão marcados e registrados, e a busca por dados de saúde em logs/código retorna vazia.

**Sinais vermelhos:** "o checklist é formalidade"; token ou exame em log "só para debugar"; analytics de terceiro instalado sem saber o que ele coleta. Qualquer um deles = dado real continua proibido.

### Etapa 4 — Habilitação em produção na Epic

**Objetivo:** sair do sandbox do jeito que a Epic manda. Produção na Epic não é uma chave que o desenvolvedor gira: é revisão + habilitação por organização.

- [ ] No fhir.epic.com, conferir tudo antes de finalizar: escopos finais (só leitura, mínimos), URLs/redirect URIs finais, descrição do app. **Depois de marcado "Ready for Production", o app não pode mais ser editado** — erro aqui custa um app novo.
- [ ] Marcar o app como **Ready for Production** e passar pela revisão da Epic.
- [ ] Entender a distribuição: com distribuição automática (USCDI), o app chega às organizações Epic compatíveis; APIs fora dessa lista exigem habilitação manual de cada organização — cada hospital/sistema de saúde decide ligar ou não o seu app, com o endpoint dele.
- [ ] Testar a conexão de produção **primeiro com a conta do próprio responsável pelo projeto**, numa organização que já habilitou o app, antes de qualquer outra pessoa.
- [ ] Confirmar o comportamento de revogação: o paciente consegue desligar o app pelo próprio MyChart, e o app respeita isso na hora.

**Pronto quando:** o app está em produção, habilitado em pelo menos uma organização real, e o responsável já usou o próprio acesso de ponta a ponta nesse ambiente.

**Sinais vermelhos:** tentar produção com app ainda em rascunho (draft) no portal; prometer a usuário que "funciona em qualquer hospital" antes da habilitação da organização dele; editar escopo depois do Ready for Production esperando que "atualize sozinho".

### Etapa 5 — Regras das lojas (Apple e Google)

**Objetivo:** o app de saúde tem regras próprias nas duas lojas. Cumprir antes de submeter, não depois da rejeição.

**Apple (App Store Review Guidelines):**

- [ ] **1.4.1** — Apps médicos são revisados com mais rigor; o app declara com clareza de onde vêm os dados e a metodologia. Nada de prometer medição que o aparelho não faz.
- [ ] **5.1.3 (saúde)** — Dado de saúde não vai para publicidade, marketing ou mineração; não se grava dado falso em apps de saúde; **não se guarda informação de saúde pessoal no iCloud** (coerente com a nossa regra de não guardar nada).
- [ ] **5.1.1** — Política de privacidade publicada e ligada no app e na loja; apps de áreas altamente reguladas (saúde) devem ser submetidos pela entidade legal responsável, não por conta pessoal improvisada.
- [ ] **3.1.1 / 3.1.2 (assinatura)** — Assinatura vendida dentro do app usa **In-App Purchase** da Apple; antes de assinar, o usuário vê com clareza o que recebe pelo preço; deve existir restauração de compras.
- [ ] **2.1** — Revisão da Apple precisa conseguir testar: conta/ambiente de demonstração e notas de revisão explicando o fluxo de login no hospital.

**Google (Google Play):**

- [ ] **Health apps declaration form** preenchido no Play Console (página de conteúdo do app) — obrigatório para app com função ou dado de saúde.
- [ ] **Política de privacidade** publicada em URL pública, ligada no Console e dentro do app, descrevendo acesso, coleta, uso e compartilhamento de dados sensíveis — batendo com a seção **Data safety**.
- [ ] **Permissões mínimas:** remover qualquer permissão que não seja necessária à função central; permissões sensíveis exigem divulgação proeminente e consentimento afirmativo do usuário.
- [ ] **Assinatura no Android** também passa pelo sistema de cobrança do Google Play, com as mesmas exigências de clareza da Apple.

**Pronto quando:** as duas submissões estão aprovadas com o app apontando para produção — não "aprovado o cadastro, o app a gente vê depois".

**Sinais vermelhos:** vender assinatura por fora da loja para "fugir da taxa"; política de privacidade genérica copiada da internet que não descreve o app de verdade; declaração de saúde do Google marcada como "não se aplica" num app que lê prontuário.

### Etapa 6 — Piloto com grupo pequeno e consentimento

**Objetivo:** primeiro contato com uso real — pequeno, consentido, monitorado e reversível.

- [ ] Grupo pequeno e conhecido (família e poucos convidados), cada um usando **a própria** conta e **o próprio** MyChart.
- [ ] Consentimento claro, em linguagem simples: o que o app lê, o que ele não guarda, como revogar (no MyChart e no app), e que é um piloto — pode ter erro.
- [ ] Canal direto de suporte com o responsável pelo projeto durante todo o piloto.
- [ ] Monitoramento sem dado de saúde: acompanhar falhas e travamentos por sinais técnicos (versão, tela, erro), nunca pelo conteúdo clínico.
- [ ] Critério de parada escrito antes de começar: ex. qualquer suspeita de vazamento, mistura de dados entre pessoas ou leitura errada de exame = piloto pausado na hora, acessos revogados, causa investigada antes de retomar.
- [ ] Revisão ao fim do piloto: o que quebrou, o que confundiu, o que precisa mudar — registrado antes de abrir para mais gente.

**Pronto quando:** o piloto roda o período combinado sem incidente de segurança, com os relatos registrados e corrigidos.

**Sinais vermelhos:** convidar "todo mundo que pediu"; piloto sem critério de parada; pedir a senha do MyChart de alguém "para configurar mais rápido" — isso nunca, em nenhuma etapa.

## 3. Sinais vermelhos gerais — pare tudo se ouvir

Qualquer uma destas frases, vinda de qualquer pessoa (inclusive do dono do projeto), significa que uma etapa está sendo pulada:

- "Testa com o meu dado mesmo, é mais rápido."
- "Pula o sandbox, o sandbox não é igual ao real mesmo."
- "O checklist de segurança a gente faz depois que funcionar."
- "Guarda esse dado no aparelho só para não buscar de novo."
- "Coloca a senha aqui que eu configuro para você."
- "Marca Ready for Production logo, depois a gente corrige."
- "Na loja a gente declara que não é app de saúde."
- "Piloto é só liberar o link para quem quiser."

A resposta correta é sempre a mesma: voltar à etapa que falta, terminá-la pelo critério de saída dela, e só então seguir.

## 4. Checklist de passagem (gate único)

Antes de dizer "estamos prontos para dado real", todas as linhas têm que estar verdadeiras ao mesmo tempo:

- [ ] Etapa 1: protótipo validado só com dado fictício
- [ ] Etapa 2: ciclo SMART completo verde no sandbox da Epic, com pacientes de teste
- [ ] Etapa 3: MASVS + checklist do projeto 100%, registrado item a item
- [ ] Etapa 4: app Ready for Production e habilitado na(s) organização(ões) do piloto
- [ ] Etapa 5: Apple e Google aprovados com as declarações de saúde corretas
- [ ] Etapa 6: piloto definido — grupo, consentimento, suporte e critério de parada escritos

Faltou uma linha = não é teste real ainda. É a etapa que falta.

## Fontes

- Epic on FHIR (portal do desenvolvedor, registro de app, sandbox e documentação): https://fhir.epic.com/
- Diretório de endpoints por organização Epic: https://open.epic.com/MyApps/Endpoints
- HL7 SMART App Launch Implementation Guide (fluxo de autorização, clientes públicos × confidenciais, PKCE): http://hl7.org/fhir/smart-app-launch/STU2/app-launch.html
- OWASP MASVS — Mobile Application Security Verification Standard (grupos de controle e perfis): https://mas.owasp.org/MASVS/
- HHS — HIPAA Minimum Necessary Requirement (limitar uso e pedido de dado de saúde ao mínimo necessário): https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/minimum-necessary-requirement/index.html
- Apple — App Store Review Guidelines (1.4.1, 3.1.1/3.1.2, 5.1.1, 5.1.3): https://developer.apple.com/app-store/review/guidelines/
- Google Play — Health Content and Services (declaração de apps de saúde, política de privacidade, permissões): https://support.google.com/googleplay/android-developer/answer/16679511

## Limites deste guia

- Este guia organiza a ordem do trabalho; **não é aconselhamento jurídico**. Antes do lançamento comercial, um advogado da área de saúde nos EUA confere HIPAA (e quando ela se aplica ao app), a regra da FTC para apps de saúde e as leis estaduais de privacidade.
- Regras de Epic, Apple e Google mudam. Na dúvida, vale o texto atual na fonte oficial ligada acima, não este resumo.
- Nenhuma pressa muda a ordem: as etapas são sequenciais porque cada uma produz a prova de que a próxima é segura.
