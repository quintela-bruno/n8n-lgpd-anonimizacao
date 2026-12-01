<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%202-Data%2C%20BI%20and%20governance-D97706?style=flat-square" alt="Track 2: Data, BI and governance">
<img src="https://img.shields.io/badge/project-9%20of%2018-64748B?style=flat-square" alt="Project 9 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🔐 Automação LGPD

### End-to-end automation of LGPD personal-data deletion requests

🇧🇷 Pedidos de exclusão de dados pessoais atendidos de ponta a ponta

<p>
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/apacheairflow/apacheairflow-original.svg" height="40" alt="Apache Airflow" title="Apache Airflow">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/dbt-labs/dbt-core@v1.8.0/etc/dbt-core.svg" height="30" alt="dbt" title="dbt">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googlebigquery" height="40" alt="BigQuery" title="BigQuery">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Compute/Lambda.png" height="40" alt="AWS Lambda" title="AWS Lambda">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" height="40" alt="JavaScript" title="JavaScript">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/slack/slack-original.svg" height="40" alt="Slack" title="Slack">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->

## Quick view · Visão rápida

### What it is · O que é

An end-to-end automation for LGPD data-erasure requests (LGPD is Brazil's data protection law, similar to GDPR): an
n8n workflow that locates the data subject across every database, checks the legal retention rules and anonymizes the
data in minutes, orchestrating the data warehouse, the legacy data lake, the CRM and the account platform. I built it at
Descomplica, the edtech where I work as Lead AI Engineer.

🇧🇷 Uma automação de ponta a ponta para pedidos de eliminação de dados pessoais previstos na LGPD: um workflow n8n
que localiza o titular em todas as bases, confere as regras legais de retenção e anonimiza os dados em minutos,
orquestrando o data warehouse, o data lake legado, o CRM e a plataforma de contas. Construí a automação na Descomplica,
edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

A common problem in the market: a customer's personal data is spread across many systems, and erasing it correctly
means finding every copy without deleting what the law requires the company to keep. The process started as three
separate automations, with one step handled by hand by another team; once the account platform exposed an
anonymization API, it became a single end-to-end workflow. Now the request is fulfilled without manual work, and the
system is designed never to erase data the law requires to be retained.

🇧🇷 Um problema comum no mercado: os dados pessoais de um cliente ficam espalhados por vários sistemas, e apagar
direito significa achar cada cópia sem eliminar o que a lei manda a empresa guardar. O processo começou como três
automações separadas, com uma etapa feita à mão por outro time; quando a plataforma de contas passou a oferecer uma
API de anonimização, ele virou um workflow único de ponta a ponta. Agora o pedido é atendido sem trabalho manual, e o
sistema foi desenhado para nunca apagar dados que a lei manda reter.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  req["📩 Erasure<br/>request<br/>via ticket"] --> hash["🔐 E-mail hashed,<br/>subject found<br/>in every DB"]
  hash --> law["⚖️ Legal<br/>retention<br/>check"]
  law --> keep["💬 Must keep:<br/>instant reply,<br/>legal basis"]
  law --> anon["🧹 Can erase:<br/>each system<br/>anonymizes"]
  anon --> done["✅ Verified,<br/>requester<br/>answered"]
  class req,keep,done canal
  class hash seg
  class anon dados
  class law destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Before any database is queried, the requester's e-mail becomes an irreversible SHA-256 hash, and only that hash
travels through the databases. The keep-or-erase decision is checked twice before any deletion. Every step is logged
in a dedicated Slack thread, and a person is only called in when a case needs human judgment.

🇧🇷 Antes de consultar qualquer base, o e-mail do titular vira um hash SHA-256 irreversível, e só esse hash circula
pelos bancos de dados. A decisão de guardar ou apagar é conferida duas vezes antes de qualquer exclusão. Cada passo
fica registrado numa thread própria no Slack, e uma pessoa só é chamada quando um caso pede julgamento humano.

### Results · Resultados

- The step that depended on another team erasing data by hand became fully automated.<br>🇧🇷 A etapa que dependia de outro time apagar dados à mão passou a ser automática.
- Requesters whose data must be retained by law (about 1 in 3 requests) get their answer in seconds.<br>🇧🇷 Quem precisa ter os dados guardados por lei (cerca de 1 em cada 3 pedidos) recebe a resposta em segundos.
- Three automations consolidated into one workflow, then integrated into the company's new data platform.<br>🇧🇷 Três automações consolidadas num único workflow, depois integrado à nova plataforma de dados da empresa.
- More than 170 automated checks run before every change, and 30 deliberately planted bugs prove the validator catches them.<br>🇧🇷 Mais de 170 verificações automáticas rodam antes de cada mudança, e 30 erros plantados de propósito provam que o validador os encontra.
- Zero divergences in 1,800 test cases comparing the new retention rule with the previous one.<br>🇧🇷 Nenhuma divergência em 1.800 casos de teste comparando a regra nova de retenção com a anterior.
- The requester's e-mail never appears in clear text in the analytical warehouse.<br>🇧🇷 O e-mail do titular nunca aparece legível no warehouse analítico.

### My role · Meu papel

I created the three original workflows in January and February 2026. From July on, I rebuilt them into a single
workflow engineered and tested as software: I led the diagnosis, designed and built the workflow and its builder,
validator and test suite, ran both migrations and operate it in production. I also built the pieces it needed in other
teams' systems, through reviewed pull requests in their repositories, and integrated it with the Dataverse data
platform (led by José Gomes), which already had its own anonymization routine. The account deletion API belongs to
another team. I used Claude Code as my development pair.

🇧🇷 Criei os três fluxos originais em janeiro e fevereiro de 2026. A partir de julho, reconstruí tudo num workflow
único, desenvolvido e testado como software: conduzi o diagnóstico, desenhei e construí o workflow e seu builder,
validador e suíte de testes, executei as duas migrações e opero a automação em produção. Também construí as peças de
que ela precisava em sistemas de outros times, por pull requests revisados nos repositórios deles, e a integrei à
plataforma de dados Dataverse (liderada por José Gomes), que já tinha sua rotina de anonimização. A API que apaga os
dados de conta é de outro time. Usei o Claude Code como par de desenvolvimento.

### Skills · Habilidades demonstradas

- Data protection and LGPD (privacy by design).<br>🇧🇷 Proteção de dados e LGPD (privacidade desde o desenho).
- Workflow automation with n8n.<br>🇧🇷 Automação de workflows com n8n.
- Data engineering: Snowflake, dbt, Apache Airflow, BigQuery.<br>🇧🇷 Engenharia de dados: Snowflake, dbt, Apache Airflow, BigQuery.
- Systems and API integration.<br>🇧🇷 Integração de sistemas e APIs.
- Security: request signing (HMAC), least privilege, secrets management.<br>🇧🇷 Segurança: assinatura de requisições (HMAC), menor privilégio, gestão de segredos.
- Risk analysis.<br>🇧🇷 Análise de riscos.
- Automated testing and software quality (mutation testing).<br>🇧🇷 Testes automatizados e qualidade de software (testes de mutação).
- Production migrations with rollback.<br>🇧🇷 Migração de sistemas em produção com rollback.
- AI-assisted engineering (Claude Code).<br>🇧🇷 Engenharia assistida por IA (Claude Code).

### Status · Status

**In production.** The version integrated with the new data platform has been running since November 2026.
Snapshot: November 2026.

🇧🇷 **Em produção.** A versão integrada à nova plataforma de dados roda desde novembro de 2026. Retrato de novembro
de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

A 131-node n8n workflow (118 logic nodes, 13 per-stage notes) that orchestrates LGPD erasure requests in 10 stages:
the ticket arrives by webhook; the e-mail becomes SHA-256 of `lower(trim(email))`; retention is read by hash from a
dbt dimension in Snowflake's PII schema, behind a freshness gate (empty or older than 48 h, it stops); the account
platform's anonymization API runs before any other change, as a second gate; the legacy BigQuery data lake gets an
existence lookup and DML on a closed table list; the request is recorded on a Zé Spot route (AWS Lambda, HMAC-SHA256
over the raw body, 24 h idempotency), which returns the hash computed in the database; retention is re-checked with
that hash; and a manual Airflow 3 DAG, triggered through the REST API with the request ID (never the hash), anonymizes
the raw, transformation and analytics layers using the platform's procedures. n8n only reads the warehouse, verifies
the result object by object, answers the ticket and keeps a Slack thread and a state sheet. The workflow JSON is
generated by a deterministic Python builder, checked by a validator with graph-reachability proofs (tested with 30
mutations) and by 176 simulated checks in Node.js, and synced by node diff through MCP, with backup.

🇧🇷 Workflow n8n de 131 nós (118 de lógica, 13 notas por etapa) que orquestra pedidos de eliminação LGPD em 10
etapas: o ticket chega por webhook; o e-mail vira SHA-256 de `lower(trim(email))`; a retenção é lida por hash numa
dimensão dbt do schema de PII do Snowflake, com trava de frescor (vazia ou com mais de 48 h, para); a API de
anonimização da plataforma de contas roda antes de qualquer outra alteração, como segunda trava; o data lake legado no
BigQuery recebe lookup por existência e DML numa lista fechada; o pedido é registrado numa rota do Zé Spot (AWS
Lambda, HMAC-SHA256 sobre corpo raw, idempotente em 24 h), que devolve o hash calculado no banco; a retenção é refeita
com esse hash; e uma DAG manual do Airflow 3, disparada pela API REST com o id do pedido (nunca o hash), anonimiza as
camadas bruta, de transformação e analítica com as procedures da plataforma. O n8n só lê o warehouse, confere o
resultado objeto a objeto, responde o ticket e mantém thread no Slack e planilha de estado. O JSON é gerado por um
builder determinístico em Python, conferido por um validador com provas de alcançabilidade no grafo (testado por 30
mutações) e por 176 checagens simuladas em Node.js, e sincronizado por diff de nós via MCP, com backup.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph CAN["Channels   "]
    TKT["Ticketing system"]
    OPS["Data team<br/>on Slack"]
  end
  subgraph APP["n8n · queue mode   "]
    TRG["Webhook and<br/>Slack Trigger retry"]
    WF["10-stage workflow<br/>hash, retention gates,<br/>anonymize, verify"]
    ALR["Alert sink"]
  end
  subgraph SEC["Security   "]
    CRED["n8n credential vault"]
    SMG["Secrets Manager,<br/>Vault + ExternalSecret"]
    RDR["Read-only<br/>Snowflake role"]
  end
  subgraph EXT["Integrated systems   "]
    APIC["Account platform<br/>anonymization API"]
    CRM["Zé Spot CRM route<br/>Lambda + Aurora"]
  end
  subgraph ORC["Orchestration · EKS   "]
    AFL["Airflow 3<br/>on-demand DAG"]
    DBT["dbt daily build"]
  end
  subgraph DAT["Data   "]
    DIM[("Snowflake<br/>retention by hash")]
    LAY[("Snowflake raw,<br/>transform, analytics")]
    BQ[("BigQuery<br/>legacy data lake")]
  end
  subgraph OBS["Audit and state   "]
    THR["Slack thread<br/>per request"]
    GSH[("Google Sheets<br/>request state")]
  end
  CAN -->|"ticket, retry"| APP
  TRG --> WF --> ALR
  SEC -.->|"secrets, least privilege"| APP
  APP -->|"DELETE, HMAC record"| EXT
  APP -->|"SELECT by hash, DML"| DAT
  APP -->|"REST trigger, request ID"| ORC
  ORC -->|"anonymize layers"| DAT
  APP -->|"audit trail"| OBS
  class TKT,OPS canal
  class TRG app
  class ALR,THR obs
  class CRED,SMG,RDR seg
  class APIC,CRM ext
  class AFL,DBT infra
  class DIM,LAY,BQ,GSH dados
  class WF destaque
  style CAN fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style SEC fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style ORC fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Main pipeline · Pipeline principal

One request, from ticket to reply: the e-mail becomes a hash before any query, retention is decided twice and each
system anonymizes its own share, with the irreversible step last. Any divergence stops the flow at the alert sink,
before the next destructive action.

🇧🇷 O caminho de um pedido, do ticket à resposta: o e-mail vira hash antes de qualquer consulta, a retenção é decidida
duas vezes e cada sistema anonimiza a sua parte, com o irreversível por último. Qualquer divergência interrompe o fluxo
no ralo de alertas, antes da ação destrutiva seguinte.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph P1["1 · Intake and decision   "]
    tk["LGPD ticket arrives by webhook"] --> hs["E-mail becomes SHA-256: only the hash travels"]
    hs --> r1{"Retention by hash: fresh dimension and subject retained?"}
  end
  subgraph P2["2 · Anonymization in each system   "]
    api["Account API: account, identity, profile (2nd gate)"] --> bq["Legacy data lake: lookup and DML on a closed list"]
    bq --> crm["CRM: HMAC-signed record, returns the official hash"]
    crm --> r2{"Same hash and retention re-checked?"}
    r2 -->|"not retained"| dag["Airflow: on-demand DAG with the request ID"]
    dag --> lay[("Warehouse: raw, transform and analytics layers")]
  end
  subgraph P3["3 · Verification and reply   "]
    cnf["Object-by-object check of the erasure runs"] --> fim["Reply to the requester, Slack thread and sheet"]
  end
  r1 -->|"not retained"| api
  r1 -->|"retained"| ret["Instant reply with the reason, nothing changed"]
  api -->|"refused: active contract"| ret
  lay --> cnf
  r2 -->|"diverges or now retained"| alr["Alert sink: stop and notify in the thread"]
  cnf -->|"error or zero rows"| alr
  class tk,fim,ret canal
  class r2,cnf app
  class bq,lay dados
  class dag infra
  class hs seg
  class alr obs
  class api,crm ext
  class r1 destaque
  style P1 fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style P2 fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style P3 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Request orchestration<br>🇧🇷 Orquestração do pedido | n8n self-hosted (queue mode), JavaScript Code nodes, IF, HTTP Request, Wait, Crypto | 10-stage workflow with gates, alerts and retry<br>🇧🇷 Workflow de 10 etapas com travas, alertas e reprocesso |
| Warehouse | Snowflake (read-only role, BI warehouse) | Retention decision by hash and verification of erasure runs<br>🇧🇷 Decisão de retenção por hash e conferência das execuções de exclusão |
| Transformation<br>🇧🇷 Transformação | dbt | Retention dimension by hash, with the requests fact table reading from it<br>🇧🇷 Dimensão de retenção por hash, com a tabela de fatos de pedidos lendo dela |
| Data orchestration<br>🇧🇷 Orquestração de dados | Apache Airflow 3 (REST API v2, restricted app role) | On-demand erasure DAG, sharing a one-slot pool with the weekly sweep<br>🇧🇷 DAG de exclusão sob demanda, com pool de uma vaga dividido com a varredura semanal |
| Legacy data lake<br>🇧🇷 Data lake legado | Google BigQuery | Existence lookup and DML on a closed table list<br>🇧🇷 Lookup por existência e DML em lista fechada de tabelas |
| CRM | Zé Spot: AWS Lambda and Aurora PostgreSQL | Idempotent request record, hash only, and communication block<br>🇧🇷 Registro idempotente do pedido, só com o hash, e bloqueio de comunicação |
| Secrets<br>🇧🇷 Segredos | n8n credential vault, AWS Secrets Manager, Vault with ExternalSecret and Argo CD | No secret in the workflow JSON<br>🇧🇷 Nenhum segredo no JSON do fluxo |
| Communication and state<br>🇧🇷 Comunicação e estado | Slack (app and Slack Trigger), Google Sheets, ticketing system API | Audit thread, per-request state, reply to the requester<br>🇧🇷 Thread de auditoria, estado por pedido, resposta ao titular |
| Workflow engineering<br>🇧🇷 Engenharia do workflow | Python (builder, validator, mutations), Node.js (simulations, sync), n8n MCP | Workflow as code, tested and synced by diff<br>🇧🇷 Workflow como código, testado e sincronizado por diff |

### Engineering highlights · Destaques de engenharia

- **n8n only reads the warehouse** → the platform rebuilds its tables daily and only its own routine reaches the raw layer → anonymization is not undone by the next build and the one-writer-per-database rule holds.<br>🇧🇷 **O n8n só lê o warehouse** → a plataforma reconstrói as tabelas todo dia e só a rotina dela alcança a camada bruta → a anonimização não é desfeita no build seguinte e respeita a regra de um escritor por banco.
- **E-mail only as SHA-256 in SQL** → the warehouse keeps the text of every query in its history → the subject's e-mail never lands in query history, in line with the platform's no-clear-text-PII rule.<br>🇧🇷 **E-mail só como SHA-256 no SQL** → o warehouse guarda o texto de toda consulta no histórico → o e-mail do titular nunca chega ao histórico, como pede a regra da plataforma de não ter PII em claro no SQL.
- **Two retention checks with a freshness gate, plus one inside the DAG** → stale data or a new purchase between check and action would cause wrongful anonymization → no destructive action without a recent, repeated decision.<br>🇧🇷 **Duas checagens de retenção com trava de frescor, mais uma dentro da DAG** → dado velho ou compra nova entre a checagem e a ação levariam a uma anonimização indevida → nenhuma ação destrutiva sem decisão recente e repetida.
- **Account API before any change** → it has its own, sometimes stricter, retention rule → if it refuses, nothing was touched and the requester gets "retained".<br>🇧🇷 **API de contas antes de qualquer alteração** → ela tem regra própria de retenção, às vezes mais protetora → se ela recusa, nada foi tocado e o titular recebe "retido".
- **Official hash computed in the database and checked against n8n's** → JavaScript `trim()` and Postgres `btrim` differ on edge characters → the DAG never runs with a hash different from the recorded one.<br>🇧🇷 **Hash oficial calculado no banco e conferido contra o do n8n** → `trim()` do JavaScript e `btrim` do Postgres divergem em caracteres de borda → a DAG nunca roda com um hash diferente do registrado.
- **The DAG receives the request ID, not the hash** → erasure is bound to a formally recorded request, so not even a valid Airflow credential can pick an arbitrary subject → defense in depth, and the hash never appears in Airflow parameters.<br>🇧🇷 **A DAG recebe o id do pedido, não o hash** → a exclusão fica presa a um pedido formal registrado, então nem uma credencial válida do Airflow escolhe um titular arbitrário → defesa em profundidade, e o hash não aparece nos parâmetros do Airflow.
- **CRM route with HMAC over the raw body and 24 h idempotency** → the HTTP node in JSON mode re-serializes the body and breaks the signature; retries must not duplicate requests → secure, repeatable recording.<br>🇧🇷 **Rota do CRM com HMAC sobre corpo raw e idempotência de 24 h** → o nó HTTP em modo JSON reserializa o corpo e quebra a assinatura; o reprocesso não pode duplicar pedido → registro seguro e repetível.
- **Workflow generated by a deterministic builder** → hand-editing over a hundred nodes is not auditable → every change has a recorded reason and the same build yields the same file byte for byte.<br>🇧🇷 **Workflow gerado por builder determinístico** → editar mais de cem nós à mão não é auditável → cada mudança tem motivo registrado e o mesmo build gera o mesmo arquivo byte a byte.
- **Validator with reachability proofs, tested by mutation** → the order of the gates is what protects the data subject → all 30 deliberately broken versions are rejected.<br>🇧🇷 **Validador com provas de alcançabilidade, testado por mutações** → a ordem das travas é o que protege o titular → 30 versões quebradas de propósito são todas reprovadas.
- **v1 execution order and inline writes** → parallel branches would finish out of order and overwrite "done" → the validator rejects new parallel branches.<br>🇧🇷 **Ordem de execução v1 e escrita em linha** → ramos paralelos terminariam fora de ordem e sobrescreveriam o "concluído" → o validador reprova ramos paralelos novos.
- **Retry from the start, with idempotent stages** → data can come back through a load while a case waits → resuming is always safe and covers re-ingestion.<br>🇧🇷 **Reprocesso do início, com etapas idempotentes** → dado pode voltar por carga enquanto o caso espera → retomar é sempre seguro e cobre a reinjeção.
- **Node-diff sync with backup, refusing active workflows and checking the published version** → in n8n, an MCP update only changes the draft → nothing reaches production without a verified publish.<br>🇧🇷 **Sync por diff de nós, com backup, que recusa fluxo ativo e confere a versão publicada** → no n8n, atualizar pelo MCP muda só o rascunho → nada chega à produção sem publicação conferida.

### Technical figures · Números técnicos

| Metric · Medida | Value · Valor |
|---|---|
| Workflow nodes (integrated version)<br>🇧🇷 Nós do workflow (versão integrada) | 131 (118 logic, 13 notes), 140 connections<br>🇧🇷 131 (118 de lógica e 13 notas), 140 conexões |
| Changes over the previous version<br>🇧🇷 Mudanças sobre a versão anterior | 61 removed, 65 new, 26 changed, 28 inherited<br>🇧🇷 61 removidos, 65 novos, 26 alterados, 28 herdados |
| Validator<br>🇧🇷 Validador | 45 checks in 15 blocks; 30 of 30 mutations rejected<br>🇧🇷 45 checagens em 15 blocos; 30 de 30 mutações reprovadas |
| Simulated tests<br>🇧🇷 Testes simulados | 176 checks (integrated version); 171 assertions (unified version)<br>🇧🇷 176 checagens (versão integrada); 171 asserções (versão unificada) |
| Pin-data acceptance in n8n<br>🇧🇷 Homologação com pin data no n8n | 11 of 11 scenarios (unified version)<br>🇧🇷 11 de 11 cenários (versão unificada) |
| Data lake tables in scope<br>🇧🇷 Tabelas do data lake no escopo | about 20, on a closed list<br>🇧🇷 cerca de 20, em lista fechada |
| Freshness gate<br>🇧🇷 Trava de frescor | empty dimension or older than 48 h blocks the decision<br>🇧🇷 dimensão vazia ou com mais de 48 h bloqueia a decisão |
| DAG wait<br>🇧🇷 Espera da DAG | polling every 60 s, up to 90 min, tolerating 5 consecutive HTTP errors<br>🇧🇷 polling a cada 60 s, até 90 min, tolerando 5 erros HTTP seguidos |
| CRM route<br>🇧🇷 Rota do CRM | per-origin rate limit and a short signature window<br>🇧🇷 limite de taxa por origem e janela curta de assinatura |
| Reply to retained requesters<br>🇧🇷 Resposta a quem fica retido | seconds<br>🇧🇷 segundos |
| Volume | tens of requests per quarter<br>🇧🇷 dezenas de pedidos por trimestre |

### Challenges solved · Desafios resolvidos

- **Owner's-rights procedures in Snowflake.** The legacy warehouse's erasure procedure runs with its owner's rights, and Snowflake reports a missing usage grant as "unknown function", not as a permission error. In the first real migration test, I traced the message to ownership and grants, aligned both with the original role and set the standard of always recreating procedures with their grants copied. Result: validated with a real case early in the migration.<br>🇧🇷 **Procedures com direitos do dono no Snowflake.** A procedure de exclusão do warehouse legado roda com os direitos do dono, e o Snowflake responde "função desconhecida", não "sem permissão", quando falta permissão de uso. No primeiro teste real da migração, rastreei a mensagem até a posse e as permissões, alinhei as duas ao papel original e fixei o padrão de recriar procedures sempre copiando as permissões. Resultado: validação com caso real logo no início da migração.
- **Idempotent retry after the key changes.** The account API replaces the account e-mail, so a retry cannot look the account up by the original address. Solution: recover the account ID, which never changes, from the request's thread, reading every message of it. Result: safe retry, proven against the reconstruction of a real thread.<br>🇧🇷 **Reprocesso idempotente depois que a chave muda.** A API de contas troca o e-mail da conta, então um reprocesso não pode buscar a conta pelo endereço original. Solução: recuperar o id da conta, que não muda, a partir da thread do pedido, lendo todas as mensagens dela. Resultado: reprocesso seguro, provado contra a reconstrução de uma thread real.
- **Draft and published versions in n8n.** n8n keeps a draft and a published version, and an MCP update only changes the draft. Solution: publish and verify that the active version equals the draft on every sync. Result: an operational rule built into the deploy process.<br>🇧🇷 **Rascunho e versão publicada no n8n.** O n8n guarda rascunho e versão publicada, e a atualização pelo MCP muda só o rascunho. Solução: publicar e conferir que a versão ativa é igual ao rascunho em toda sincronização. Resultado: regra operacional embutida no processo de deploy.
- **Migrating without breaking callers.** The ticketing system and the Slack app point to fixed endpoints. Solution: keep the same webhook endpoint and reuse the Slack Trigger's webhook identity across versions. Result: cutover and rollback without touching any external system.<br>🇧🇷 **Migrar sem quebrar quem chama o fluxo.** O sistema de tickets e o app do Slack apontam para endereços fixos. Solução: manter o mesmo endereço de webhook e reaproveitar a identidade de webhook do Slack Trigger entre versões. Resultado: virada e rollback sem tocar em nenhum sistema externo.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, audience, scope and functional and non-functional requirements<br>🇧🇷 Contexto, problema, objetivos, público, escopo e requisitos funcionais e não funcionais |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, component, sequence (released, retained, stop and retry) and deployment diagrams; structural decisions<br>🇧🇷 Diagramas de contexto, componentes, sequências (pedido liberado, retido, parada e reprocesso) e implantação; decisões estruturais |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Catalog of workflow functions, by group<br>🇧🇷 Catálogo de funções do workflow, por grupo |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | What is read and written in each system, data model, pseudonymization and integration contracts<br>🇧🇷 O que é lido e escrito em cada sistema, modelo de dados, pseudonimização e contratos de integração |
| [05 — Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Where each piece runs, workflow deploy pipeline, deploy of external pieces, cutover and rollback<br>🇧🇷 Onde cada peça roda, pipeline de deploy do workflow, deploy das peças externas, virada e rollback |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Privacy by design, gates, credentials, scope isolation and threats addressed<br>🇧🇷 Privacy by design, travas, credenciais, isolamento de escopo e ameaças tratadas |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Per-request logs, communication principles, alerts, retry runbook and DAG monitoring<br>🇧🇷 Registros por pedido, princípios de comunicação, alertas, runbook de reprocesso e monitoramento da DAG |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Builder, validator with path gates, mutations, simulations, pin data and process<br>🇧🇷 Builder, validador com travas de caminho, mutações, simulações, pin data e processo |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | ADRs, engineering problems solved, lessons and next steps<br>🇧🇷 ADRs, problemas de engenharia resolvidos, lições e próximos passos |
| [10 — Workflow stages · Etapas do fluxo](docs/10-etapas-do-fluxo.md) | The 10 stages with inputs, decision and outputs, alerts, retry and ordering guarantees<br>🇧🇷 As 10 etapas com entradas, decisão e saídas, alertas, reprocesso e garantias de ordem |
| [11 — Risk analysis · Análise de riscos](docs/11-analise-de-riscos.md) | The "devil's advocate" method, risk categories, gates and go-live conditions<br>🇧🇷 O método "advogado do diabo", as categorias de risco, as travas e as condições para ligar |
| [12 — Evolution and migration · Evolução e migração](docs/12-evolucao-e-migracao.md) | From three automations to the integrated version: timeline, diagrams of each version and comparison<br>🇧🇷 Das três automações à versão integrada: linha do tempo, diagramas de cada versão e comparação |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/lens-finops-ia">⬅️ 💸 <b>Lens</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/n8n-queue-mode-eks"><b>n8n no Amazon EKS</b> ☸️ ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | 📍 **🔐 Automação LGPD** | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
