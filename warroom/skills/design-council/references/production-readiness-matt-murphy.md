# Production Readiness — referência do Matt Murphy pra mesa de design

Fonte: Matt Murphy (@mattmurphyai), *Not Murphy's Law* (2026) e *DIY Vibecoding Kit* (mattmurphy.ai). Ele senta na mesa executiva; esta folha é a parte do método dele que a mesa de design usa ao julgar se um produto tá pronto pra usuário real.

## A ideia central

Um demo tem 2 camadas (frontend e backend). Produção tem 13. A IA entrega bem as camadas 1–5 e isso leva o produto a ~80% — é exatamente aí que a maioria para e quebra na mão do primeiro usuário.

## As 13 camadas (as 5 que a IA acerta)

1. Frontend
2. APIs & lógica de backend
3. Banco de dados & armazenamento
4. Autenticação & permissões
5. Hospedagem & deploy

As camadas 6–13 são o restante da superfície de produção — segurança, infraestrutura, tratamento de erro, arquitetura de dados de verdade e experiência do usuário sem exceção. No kit dele, o Módulo 08 (Production Readiness Checklist) trata segurança, infraestrutura e UX como **inegociáveis: 100% completos antes de qualquer usuário real tocar no app, sem exceção**.

## Vibe-code-then-finish

Deixar a IA fazer o que ela faz bem (o primeiro 80%, rápido) e depois fechar sistematicamente cada lacuna antes de publicar. O erro não é programar com IA; o erro é publicar o rascunho.

## Como a mesa usa

- Ao avaliar um design ou protótipo, perguntar: isto é o demo de 80% ou o produto de 13 camadas?
- UX entra na checklist de prontidão como item inegociável, não como polimento posterior.
- Dados que ele cita (página do kit): 65% dos apps feitos por vibe coding têm problemas de segurança (Escape.tech, 2026) — tratar como número de marketing dele, não como pesquisa auditada.
