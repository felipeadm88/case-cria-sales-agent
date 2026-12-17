# Case — Cria Sales Agent: prospecção automatizada (e governada) por IA

Agente de prospecção comercial da Agência Cria — parte do "Cria Growth OS"
(CRM, aquisição, lifecycle e crescimento multicanal). Descobre e qualifica
leads, prepara abordagens personalizadas com IA e executa outreach por
Instagram DM em navegador real — sob uma cadeia de guards que impede o agente
de fazer qualquer besteira cara sozinho.

> **Case de portfólio.** Código proprietário privado. Este repositório
> documenta a arquitetura, as decisões de governança e o desenho de medição.

---

## O problema

DM fria em massa no Instagram é proibida pela API oficial e arriscada no
manual: perfil banido, mensagem genérica ignorada, lead qualificado perdido.
O desafio não é "automatizar envio" — é automatizar **descoberta, qualificação
e personalização** com controle de risco real: identidade correta, cadência
humana, conteúdo relevante e supervisão onde a máquina não deve decidir.

## O que o agente faz

Pipeline: `DISCOVERY → QUALIFICATION → PROSPECTING INTELLIGENCE → PRIORITY →
MESSAGE STRATEGY → copy única → GUARD → requestSend() → CHANNEL`.

- **Descoberta:** Instagram (seguidores de seeds curados) + diretórios
  públicos, com dedupe multi-fonte (escala: milhares de perfis varridos,
  ~1 mil leads no CRM, ~2/3 qualificados).
- **Qualificação:** regras determinísticas por vertical (fit de ICP,
  `QUALIFIED | POSSIBLE | DISQUALIFIED | UNKNOWN`) — nunca heurística solta de LLM.
- **Mensagem:** 1ª DM construída com gancho real e verificável do perfil, uma
  feature do produto e um microAsk único sem link; copy vinda de gerador único.
- **Estado atual do produto:** modo `manual_outbound` — a automação prepara
  rascunhos supervisionados (meta 50/dia por workspace) e o envio/resposta é
  humano. Ou seja: o sistema foi desenhado para o envio automático, mas opera
  com o freio de mão puxado por decisão de produto.

## Stack

- **Next.js 16 + React 19** (modular monolith, TypeScript strict, Zod) · **SQLite (WAL) + Drizzle** com migrations próprias
- **Worker Node separado** (executor único): jobs duráveis com fila, retries, locks, outbox idempotente, dead-letter e heartbeats
- **Playwright + extensão Chrome própria** (WebSocket local, mutex por conta, perfis isolados) — a escrita no canal acontece no navegador autenticado do operador
- **Roteamento híbrido de IA** (Luna/Terra/Sol com fallbacks) — o LLM retorna decisões; nunca toca banco, CRM ou navegador
- **Integrações:** Google Ads (conversões idempotentes), Meta (Lead Forms, CAPI), GA4, Chatwoot opcional
- **Schedulers** no Windows Task Scheduler (loop de prospecção, discovery, follow-ups D3/D7)
- **Vitest + Playwright** (E2E), dry-runs de campanha

## Decisões técnicas (e por que existem)

1. **Porta única de envio `requestSend`, fail-closed.** Toda mensagem passa,
   em ordem: identidade → lock de conversa → estado → DNC/bloqueio →
   idempotência → cooldown/cadência (piso 24h entre toques, máx. 2 follow-ups)
   → janela comercial → duplicata (exata e semântica) → rate limit →
   revalidação antes do clique. Não existe "outro caminho" para enviar.

2. **Identidade de vendas BRAND-ONLY, decidida em código.** Só a identidade
   oficial da marca envia; perfil pessoal é bloqueado em hard; o LLM nunca
   escolhe a identidade (se sugerir, a sugestão é ignorada); conta logada
   diferente da esperada → `INSTAGRAM_ACCOUNT_MISMATCH`, zero escrita.

3. **Limites anti-detecção como regra de produto.** Teto diário por workspace,
   1º toque novo a cada 45 min, nunca envio em lote, janela comercial com fim
   de semana reduzido e orçamento de chamadas por minuto com cooldown
   progressivo em 429.

4. **IA decide, mas não executa.** O provider de IA devolve uma decisão; quem
   persiste, audita e executa é o Worker determinístico. Cadeia de fallback de
   modelos termina em `HUMAN_REVIEW_REQUIRED` — nunca em "manda ver".

5. **Riscos como source of truth versionada.** Uma matriz de riscos com IDs
   imutáveis (#3–#113) descreve cada modo de falha (identidade, conteúdo,
   cadência, browser safety, privacidade) e é auditada em runtime — a decisão
   do guard vira log estruturado, não memória de conversa.

6. **O agente nunca pode, sozinho:** ligar o motor (ato humano), receber
   dinheiro, ativar campanha ou orçamento, criar desconto, expandir ICP, mudar
   identidade/oferta/política DNC ou responder thread ambígua. Takeover humano
   bloqueia novas ações do agente no caso.

7. **Experimentação com disciplina estatística.** Variantes persistentes por
   lead (copy/ângulo/timing); com amostra mínima não atingida, o resultado sai
   como `TREND`, nunca `WINNER`.

## Como é medido

Funil padronizado pós-execução: `DISCOVERED → QUALIFIED → CONTACTED → REPLIES
→ POSITIVE_REPLIES → LINKS_SENT → CLICKS → REGISTRATIONS`, com taxas por
fonte, por cópia e por variante de experimento, atribuição
envio → cadastro → trial → assinatura, telemetria estruturada de cada decisão
de guard e dashboards executivos com regras explícitas de comparativo (% para
contagens, p.p. para taxas; amostra pequena não gera conclusão).

## Aprendizados documentados

- No 1º toque, dizer o que a plataforma faz converte melhor que puxar assunto;
  recurso casado com o perfil do lead vale mais que lista de features.
- CTA direto ("link para testar") > CTA genérico.
- Clique em segundos após o envio costuma ser scanner, não humano — não
  contar como interesse sem reavaliar depois.

## Galeria

| | |
|---|---|
| ![Visão de aquisição](docs/prints/visao-aquisicao.png) | ![Leads](docs/prints/leads.png) |
| ![Visão executiva do crescimento](docs/prints/visao-executiva.png) | |

## Outros cases do portfólio

- [Case — NexoFlow](https://github.com/felipeadm88/case-nexoflow) — SaaS de gestão estratégica e de processos (com código aberto neste repo)
- [Case — PsiqueFlow](https://github.com/felipeadm88/case-psiqueflow)
- [Case — Diário do Psique](https://github.com/felipeadm88/case-diario-do-psique)
