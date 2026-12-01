# 01 · Visão geral e escopo

Retrato de novembro de 2026.

## Contexto

A LGPD dá ao titular de dados o direito de pedir a eliminação ou a anonimização dos seus dados pessoais, ressalvados
os casos em que a empresa precisa guardá-los por obrigação legal ou contratual. Numa edtech com várias unidades de
negócio, um mesmo aluno ou lead deixa rastro em muitos lugares ao mesmo tempo:

- no **warehouse analítico** (primeiro um Snowflake legado, depois a nova plataforma de dados, a Dataverse);
- num **data lake legado no BigQuery**, com tabelas históricas de leads, inscrições e pesquisas;
- nos **sistemas de produção**: a conta de login, o serviço de identidade e o perfil do aluno;
- no **CRM** (primeiro uma ferramenta SaaS, depois o Zé Spot, CRM próprio da empresa);
- no **sistema de tickets** do atendimento, por onde o pedido chega.

O pedido do titular entra como um ticket aberto pelo atendimento. A partir daí, alguém precisa decidir se a pessoa
pode ser anonimizada, descobrir onde o dado dela está, anonimizar cada sistema pela porta certa, conferir o resultado
e responder o ticket.

## O problema

Os três fluxos originais, criados pelo Bruno entre janeiro e fevereiro de 2026, eram **três workflows n8n
assíncronos**, ligados entre si por um callback do warehouse, por uma menção a um bot no Slack e por uma planilha que
fazia o papel de estado compartilhado. Em julho de 2026, o Bruno retomou o processo para evoluí-lo. Os motivadores:

| Motivador | O que pedia |
|---|---|
| **Etapa de outro time no meio do processo.** A conta, a identidade e o perfil do aluno eram anonimizados pelo time dono da plataforma de contas, que confirmava na thread do Slack | A plataforma de contas passou a oferecer uma API de anonimização, e a etapa podia virar automática |
| **Três fluxos ligados por estado externo** | Consolidar num workflow dá visão de ponta a ponta e estado claro de cada pedido |
| **Volume baixo** (dezenas de pedidos por trimestre) | Cada caminho roda poucas vezes; por isso o teste com caso real entrou cedo e toda parada gera alerta explícito |
| **Decisões por texto e nome de tabela** | Decidir por campos estruturados deixa o fluxo estável diante de mudanças em outros sistemas |

Em outubro de 2026 o warehouse legado começou a ser desligado e os dados migraram para a Dataverse, que tem regras
próprias: cada banco tem um único escritor, a retenção LGPD existe num lugar só e nenhum SQL recebe e-mail em claro.
O fluxo precisava mudar de papel: deixar de **executar** a anonimização no warehouse e passar a **orquestrar** o pedido
entre os sistemas.

## Objetivos

1. **Automatizar de ponta a ponta.** Uma pessoa só age quando um caso pede julgamento humano ou quando não existe
   automação.
2. **Nunca anonimizar quem não pode ser anonimizado.** A regra de ouro do projeto: na dúvida, o fluxo retém e chama
   uma pessoa.
3. **Privacy by design.** O e-mail só chega ao warehouse como hash SHA-256; CPF não circula no Slack; o fluxo não lê
   dado pessoal para descobrir onde ele está.
4. **Responder o titular com o que de fato foi feito**, sem jargão técnico e sem prometer mais do que aconteceu.
5. **Rastreabilidade.** Cada pedido tem uma thread única no Slack, uma linha de estado na planilha e o histórico no
   ticket.
6. **Manutenção como código.** O workflow é gerado por um builder, conferido por validadores e testes, e sincronizado
   com o n8n por diff, com backup.

## Público

| Quem | O que recebe do sistema |
|---|---|
| Titular dos dados | Resposta no ticket: retido (com o motivo e até quando) ou anonimizado (com o que foi feito e o que fica por obrigação legal) |
| Time de atendimento | Ticket atualizado e fechado sem intervenção |
| Time de dados (operação) | Thread por pedido como log de auditoria, alertas com menção e um caminho de reprocesso |
| Times donos dos sistemas tocados | Chamadas pelas portas oficiais de cada sistema e menção só quando a etapa deles pede ação |

## Escopo da versão atual

**Dentro:**

- pedidos de exclusão e anonimização que chegam pelo sistema de tickets com e-mail;
- unidades de negócio cobertas pela nova plataforma de dados: pré-vestibular, pós-graduação, cursos livres e soluções
  corporativas (B2B);
- checagem de retenção por hash do e-mail, na regra publicada pela plataforma de dados;
- anonimização na origem (conta, identidade e perfil) pela API de anonimização da plataforma de contas;
- lookup e anonimização numa lista fechada de cerca de 20 tabelas do data lake legado no BigQuery;
- registro formal do pedido no Zé Spot, que também bloqueia a comunicação com o titular;
- disparo da anonimização na Dataverse por uma DAG sob demanda do Airflow, com conferência do resultado;
- resposta e fechamento do ticket.

**Fora, por decisão de projeto:**

- **Bases e sistemas da graduação.** O fluxo se isola **pelo sistema**: só toca no que pertence às unidades cobertas.
  O que é exclusivo da graduação segue com o processo do time responsável. O isolamento é conferido por um validador
  estrutural, que reprova o workflow se ele citar um dataset, uma credencial ou um termo fora do escopo.
- **Pedidos só com CPF.** Sem e-mail não há hash nem decisão automática; o pedido vai para tratamento manual.
- **Escrita direta no warehouse.** O n8n só lê; quem anonimiza é a rotina da própria plataforma.

## Requisitos

**Funcionais**

| # | Requisito |
|---|---|
| RF1 | Filtrar os tickets de LGPD e ignorar os demais |
| RF2 | Extrair do corpo do ticket o e-mail do titular, ignorando endereços do domínio corporativo |
| RF3 | Decidir a retenção pela regra oficial, por hash, e responder na hora quem fica retido |
| RF4 | Anonimizar todas as contas ligadas ao e-mail na plataforma de contas, uma chamada por conta |
| RF5 | Descobrir em quais tabelas do data lake o titular aparece e anonimizar as tabelas automatizáveis |
| RF6 | Registrar o pedido de forma idempotente na porta oficial da plataforma de dados |
| RF7 | Disparar a anonimização na plataforma e conferir, objeto a objeto, o que foi alterado |
| RF8 | Responder e fechar o ticket só quando todas as etapas confirmarem |
| RF9 | Permitir retomar qualquer parada pelo Slack, reprocessando o pedido desde o início |

**Não funcionais**

| # | Requisito |
|---|---|
| RNF1 | Nenhuma ação destrutiva sem duas checagens de retenção e sem a checagem de frescor do dado de decisão |
| RNF2 | E-mail em claro nunca enviado ao warehouse; CPF nunca publicado no Slack |
| RNF3 | Todas as etapas destrutivas idempotentes; reprocessar não repete o que já foi feito |
| RNF4 | Nenhum segredo no JSON do workflow; credenciais no cofre do n8n |
| RNF5 | Nenhuma alteração chega à produção sem validação local, OK explícito e conferência da versão publicada |
| RNF6 | Silêncio quando está tudo bem: o canal só recebe o início, a conclusão, os erros e os pedidos de ação |
