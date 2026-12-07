# Guia de Ferramentas GitHub — código, design e segurança

Ferramentas para desenvolver projetos usando só o GitHub e software
open source que roda dentro dos próprios repositórios. Nenhum serviço
externo, nenhuma conta fora do GitHub: a regra é a mesma deste repo —
o que ajuda a desenvolver projetos mora aqui, sob nosso controle,
como a cópia da skill de motion em `skills/`.

## Quando usar

- **Projeto novo:** monte o pacote inicial (seção 4) junto com a Fase 0
  do guia de estruturação.
- **Projeto existente:** adote na ordem da seção 4, um item por vez.
- **Projeto com dados sensíveis de clientes** (saúde, finanças,
  dados pessoais): a seção de segurança não é opcional.

## 1. Código — organização e melhora

| Ferramenta | O que faz |
|---|---|
| GitHub Actions | CI a cada PR: testes, lint, build. Nativo do GitHub. |
| Biome | Lint e checagem de código; config no repo. |
| dependency-cruiser | Regras de fronteira entre módulos (a regra da dependência do guia de estruturação) validadas na CI. |
| Knip | Encontra arquivos, exports e dependências mortos. |
| Commitlint + Husky | Convenção de mensagens de commit e hooks de pré-commit na máquina local. |
| Templates de Issue/PR + CODEOWNERS | Arquivos em `.github/`; fazem toda PR citar a Issue dela. |
| Danger JS | Roda nas Actions e cobra as regras da PR automaticamente (Issue citada, descrição, tamanho). |
| Stryker | Teste de mutação: prova que os testes pegam bugs de verdade. |
| GitHub Projects | Quadro de Issues, nativo. |
| GitHub Releases | Versões e changelog dos releases, nativo. |

Relatórios de cobertura e qualidade saem da própria CI (ex.: cobertura
do Jest publicada como artefato da PR) — sem serviço externo de
relatório.

## 2. Design

| Ferramenta | O que faz |
|---|---|
| Design Motion Principles | A skill deste repo (`skills/design-motion-principles/`): motion com propósito, skeleton, acessibilidade de movimento. |
| Storybook | Catálogo vivo dos componentes do sistema, dentro do repo. |
| Loki | Teste de regressão visual por screenshot, open source, roda na CI (sem serviço externo de comparação visual). |
| Style Dictionary | Tokens de design (cores, tipografia, espaçamento) num arquivo só, gerando os valores para cada plataforma. |
| Lucide | Conjunto único de ícones, como dependência do projeto. |
| Reanimated / Lottie | Motor de animação e animações feitas por designer, como bibliotecas do projeto — não serviços. |

## 3. Segurança — obrigatório com dados de clientes

| Ferramenta | O que faz |
|---|---|
| Dependabot | Nativo do GitHub: alertas de vulnerabilidade e PRs automáticos de atualização. Config em `.github/dependabot.yml`. |
| gitleaks | Open source: varre commits e PRs atrás de segredos vazados; roda como passo da CI e como pré-commit. |
| Semgrep OSS | Open source: análise estática de segurança (SAST) nas Actions, com as regras guardadas no repo. |
| OSV-Scanner | Open source (Google): confere o lockfile contra o banco de vulnerabilidades OSV, nas Actions. |
| TruffleHog | Open source: varredura profunda de segredos em todo o histórico git. |
| npm audit | Embutido no npm: auditoria de dependências como passo da CI. |
| MobSF | Open source: análise de segurança de app mobile compilado (APK/IPA); roda na máquina local (Docker), não é serviço. |
| GitHub Artifact Attestations | Nativo: proveniência assinada dos builds de release, guardada no GitHub. |
| OpenSSF Scorecard | Open source: checagens de cadeia de suprimentos como Action, resultado na aba de segurança do próprio GitHub. |

**Nota sobre o GitHub Advanced Security:** em repositórios privados,
o secret scanning e o CodeQL do GitHub são pagos (add-on). gitleaks e
Semgrep OSS cobrem esse papel dentro da própria CI, sem custo e sem
sair do GitHub.

**Configurações nativas que acompanham:** 2FA na conta, repositório
privado, proteção de branch com revisão obrigatória na `main`
(em repo privado, exige GitHub Pro/Team).

**Fora, de propósito:** serviços externos de varredura, relatório ou
observabilidade (Snyk, Socket, SonarCloud, Codecov, Chromatic,
nuvens de erro). Dado de cliente e telemetria de projeto não vão para
a nuvem de terceiros por padrão; se um dia forem necessários, é uma
decisão separada e registrada — nunca o caminho automático.

## 4. Ordem de adoção

1. **Pacote inicial (junto com a Fase 0):** Actions rodando testes e
   lint, Dependabot configurado e alertas ligados, gitleaks +
   Semgrep + OSV-Scanner na CI, templates de Issue/PR,
   dependency-cruiser.
2. **Em seguida:** Storybook + Loki, Style Dictionary, ícones e
   motor de animação do projeto.
3. **Antes de tocar dado real de cliente:** MobSF no build,
   TruffleHog no histórico, Artifact Attestations nos releases,
   proteção de branch revisada.

## Limites deste guia

- É uma lista viva: ferramenta que para de ser mantida sai da lista.
- Ferramenta não substitui processo: Issues, PRs, revisão humana e
  ADRs continuam sendo os guias de estruturação e de boas práticas.
