# Cria Sales Agent — prospecção com IA e supervisão humana

Módulo de aquisição do "Cria Growth OS" (CRM, campanhas e crescimento) da
Agência Cria. Ele descobre e qualifica leads — psicólogos para o PsiqueFlow
e lojas sem e-commerce para a Agência Cria — e prepara a primeira abordagem
personalizada no Instagram, com IA, dentro de limites rígidos de risco.

## O que é

Um funil automatizado de prospecção: descoberta (Instagram e diretórios
públicos) → qualificação por regras do negócio → inteligência de prospecção
(ângulo, recurso do produto e objetivo da abordagem) → mensagem única gerada
por IA → checagem de governança → envio pelo navegador real do operador.
Hoje ele opera assistido: prepara rascunhos supervisionados e o envio, a
resposta e o fechamento são humanos.

## Por quê

DM fria em massa é proibida pela API oficial do Instagram e arriscada no
manual: perfil banido, mensagem genérica ignorada, lead bom perdido. O
desafio não era "mandar mais mensagens", e sim automatizar descoberta,
qualificação e personalização sem perder o controle: identidade sempre da
marca, cadência humana, conteúdo verificável e um humano onde a máquina não
deve decidir sozinha.

## Como

**Uma única porta de envio, com freio.** Toda mensagem passa pelas mesmas
checagens, em ordem: identidade da marca → conversa já existente → bloqueio
(opt-out) → duplicata → cadência (piso de 24h entre toques, no máximo 2
follow-ups) → janela comercial → limite diário. Se qualquer checagem falha,
não envia. Não existe caminho alternativo.

**Identidade decidida em código, nunca pelo modelo.** Só a conta oficial da
marca prospecta; perfil pessoal está bloqueado como identidade de vendas.
Se a conta logada no navegador não for a esperada, o sistema para e não
escreve nada.

**A IA sugere; quem executa é o sistema.** Os modelos de IA devolvem uma
decisão estruturada (qualificar, angle, texto) — nunca acessam o banco, o
CRM ou o navegador diretamente. A cadeia de modelos termina em revisão
humana, nunca em "manda ver". E há coisas que o agente nunca faz sozinho:
ligar a automação, receber dinheiro, ativar campanha ou orçamento, criar
desconto, mudar público-alvo ou responder thread ambígua.

**Mensagem com gancho real.** A primeira DM usa um fato verificável do perfil
do lead, apresenta um recurso do produto que combina com ele e faz um único
pedido pequeno, sem link. Nada de elogio inventado ou lista de features.

**Experimento com critério.** Variantes de texto/ângulo são persistidas por
lead; sem amostra suficiente, o resultado sai como tendência — nunca como
"vencedor" estatístico.

## Com o que

- **Web:** Next.js 16 + React 19 + TypeScript + Zod (monólito modular)
- **Dados e execução:** SQLite (WAL) + Drizzle; Worker Node com jobs duráveis (fila, retries, locks, log de auditoria)
- **Canal:** Playwright + extensão Chrome própria — a escrita acontece no navegador autenticado do operador, com perfil isolado por conta
- **IA:** cadeia de modelos com fallback (decisão estruturada, sem acesso a dados/canais)
- **Integrações:** Google Ads, Meta (Lead Forms/CAPI), Google Analytics, Chatwoot opcional
- **Qualidade:** Vitest + Playwright (E2E) e dry-runs de campanha

## Resultado

Operação documentada em escala inicial: milhares de perfis varridos em
diretórios públicos, cerca de mil leads no CRM e aproximadamente dois terços
qualificados. O uso é acompanhado pelo funil completo — descoberta →
qualificação → abordagem → resposta → cadastro — com medição de uso e
engajamento por coorte/origem, taxas por variante de experimento e
atribuição envio → cadastro → trial → assinatura. Taxas finais de conversão
não são divulgadas neste case. Aprendizado registrado do primeiro lote: no
primeiro toque, dizer o que a plataforma faz converte melhor que "puxar
assunto", e clique em segundos após o envio costuma ser scanner, não humano.

## Galeria

| | |
|---|---|
| ![Visão de aquisição](docs/prints/visao-aquisicao.png) | ![Leads](docs/prints/leads.png) |
| ![Visão executiva do crescimento](docs/prints/visao-executiva.png) | |

## Outros cases do portfólio

- [Case — NexoFlow](https://github.com/felipeadm88/case-nexoflow) — SaaS de gestão estratégica e de processos (com código aberto neste repo)
- [Case — PsiqueFlow](https://github.com/felipeadm88/case-psiqueflow)
- [Case — Diário do Psique](https://github.com/felipeadm88/case-diario-do-psique)
