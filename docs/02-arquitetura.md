# 02 · Arquitetura

Retrato de novembro de 2026, versão integrada à nova plataforma de dados (em produção desde novembro de 2026). A evolução
das versões anteriores está em [12-evolucao-e-migracao.md](12-evolucao-e-migracao.md).

## Princípio

**O n8n pergunta e pede; quem apaga é o dono de cada sistema.**

- No warehouse, o n8n só **lê** (a decisão de retenção e o resultado da anonimização). Quem anonimiza é a rotina da
  própria plataforma de dados, disparada pelo Airflow.
- Na origem, a anonimização da conta, da identidade e do perfil é feita pela API do time dono.
- No CRM, o pedido entra por uma rota autenticada do próprio CRM.
- O n8n coordena a ordem, aplica as travas, registra cada passo e responde o ticket.

O motivo é prático: a plataforma reconstrói suas tabelas todo dia a partir da camada bruta. Um `UPDATE` feito pelo
n8n numa tabela analítica seria desfeito no build seguinte, e só a rotina da plataforma alcança também a camada bruta.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  TK["Sistema de tickets do atendimento"] -- "webhook do ticket" --> N8N["n8n: workflow LGPD"]
  SL["Slack: canal do fluxo"] -- "menção ao bot (reprocesso)" --> N8N
  N8N -- "thread única por pedido" --> SL
  N8N -- "estado por pedido" --> GS["Google Sheets: planilha de controle"]
  N8N -- "leitura por hash" --> SF[("Snowflake: Dataverse")]
  N8N -- "uma chamada por conta" --> API["API de anonimização da plataforma de contas"]
  N8N -- "lookup e DML em lista fechada" --> BQ[("BigQuery: data lake legado")]
  N8N -- "POST assinado com HMAC" --> ZS["Zé Spot: rota de pedido LGPD (AWS Lambda)"]
  N8N -- "API REST: token, disparo, status, resultado" --> AF["Airflow: DAG de exclusão sob demanda"]
  AF -- "procedures de anonimização" --> SF
  ZS -- "pedido gravado só com o hash" --> PG[("Banco do CRM")]
  PG -- "ingestão diária" --> SF
  N8N -- "atividade e status" --> TK
  class TK,SL canal
  class GS,SF,BQ,PG dados
  class AF infra
  class API,ZS ext
  class N8N destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph ENT["Entrada   "]
    WH["Webhook do ticket"]
    STR["Slack Trigger: menção ao bot"]
  end
  subgraph WF["Workflow n8n: 10 etapas   "]
    E1["① Triagem e extração"]
    E2["② Thread e hash provisório"]
    E3["③ Frescor e retenção (1ª)"]
    E4["④ Retido: responde e fecha"]
    E5["⑤ API de contas (2ª trava)"]
    E6["⑥ Data lake: lookup e DML"]
    E7["⑦ Registro no CRM (HMAC)"]
    E8["⑧ Frescor e retenção (2ª)"]
    E9["⑨ DAG sob demanda"]
    E10["⑩ Conferência e fechamento"]
    AL["Ralo de alertas"]
    RP["Reprocesso"]
  end
  subgraph g_dados["Plataforma de dados   "]
    DIM[("Dimensão de retenção por hash")]
    RUNS[("Execuções de exclusão")]
    DAG["DAG de exclusão sob demanda"]
    PROC["Procedures de anonimização"]
  end
  subgraph ORIG["Sistemas de origem   "]
    APIC["API da plataforma de contas"]
    ROTA["Rota LGPD do Zé Spot"]
    BQ[("Data lake legado")]
  end
  subgraph REG["Registro   "]
    THR["Thread no Slack"]
    PLAN["Planilha de controle"]
    TCK["Ticket"]
  end
  WH --> E1 --> E2 --> E3
  STR --> RP --> E1
  E3 -->|retido| E4
  E3 -->|"não fica"| E5
  E5 -->|"recusa da origem"| E4
  E5 -->|segue| E6 --> E7 --> E8 --> E9 --> E10
  E3 -.-> DIM
  E8 -.-> DIM
  E5 -.-> APIC
  E6 -.-> BQ
  E7 -.-> ROTA
  E9 -.-> DAG --> PROC
  E10 -.-> RUNS
  E3 & E5 & E7 & E8 & E9 & E10 -->|falha| AL
  E2 & E10 & AL --> THR
  E2 & E4 & E10 & AL --> PLAN
  E4 & E10 --> TCK
  class WH,STR,TCK canal
  class E1,E2,E4,E5,E6,E7,E9,E10,RP app
  class DIM,RUNS,PROC,BQ,PLAN dados
  class DAG infra
  class AL,THR obs
  class APIC,ROTA ext
  class E3,E8 destaque
  style ENT fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style WF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style g_dados fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style ORIG fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style REG fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Papel | Quem constrói e opera |
|---|---|---|
| Workflow n8n | Orquestra o pedido em 10 etapas, com travas, alertas e reprocesso | Bruno |
| Builder, validador e testes (Python e Node.js) | Geram o JSON do workflow a partir do export, conferem a estrutura e simulam os nós de código | Bruno |
| Script de sincronização | Sobe o JSON para o n8n por diff de nós, com backup e releitura | Bruno |
| Dimensão de retenção por hash (dbt, no schema de PII da Dataverse) | Um hash por linha, com a decisão de retenção do dia, o motivo e a data até quando | Bruno, por PR no repositório da Dataverse |
| Papel de leitura do n8n no Snowflake | Lê só a visão de retenção e a tabela de execuções de exclusão, num warehouse de BI | Bruno, por PR |
| DAG de exclusão sob demanda (Airflow) | Recebe o id de um pedido, relê o hash no banco do CRM, refaz a checagem de retenção e anonimiza só aquele pedido | Bruno, por PR; reaproveita as procedures da plataforma |
| Acesso do n8n à API do Airflow | Usuário de serviço com um papel que só enxerga essa DAG; senha no Vault | Bruno, por PR |
| Rota autenticada de pedido LGPD no Zé Spot | AWS Lambda + função no banco do CRM: grava o pedido só com o hash e bloqueia o contato, sem criar contato novo; idempotente em 24 h | Bruno, por PR no repositório do Zé Spot |
| Procedures de anonimização e varredura semanal | Pseudonimizam as camadas bruta, de transformação e analítica; repetem todo pedido toda semana | Time da Dataverse (plataforma construída por José Gomes) |
| API de anonimização da plataforma de contas | Anonimiza conta de login, identidade e perfil do aluno em produção, com trava própria de contrato ativo | Outro time |

## Sequência de um pedido que pode ser anonimizado

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(224,242,254) Atendimento
    participant T as Sistema de tickets
  end
  box rgb(220,252,231) Automação
    participant N as n8n
  end
  box rgb(254,243,199) Warehouse
    participant S as Snowflake (leitura)
  end
  box rgb(245,245,244) Sistemas de origem
    participant A as API de contas
    participant B as BigQuery
    participant Z as Zé Spot
  end
  box rgb(226,232,240) Orquestração de dados
    participant F as Airflow
  end
  T->>N: ticket LGPD (webhook)
  N->>T: status em atendimento
  N->>N: thread no Slack e hash provisório SHA-256
  N->>S: frescor da dimensão e decisão por hash
  S-->>N: não fica retido
  N->>A: anonimizar cada conta do e-mail
  A-->>N: relatório por serviço
  N->>B: lookup (só nomes de tabela) e DML permitido
  N->>Z: registrar pedido (HMAC, corpo raw)
  Z-->>N: id do pedido e hash calculado no banco
  N->>S: 2ª checagem com o hash da rota
  N->>F: disparar DAG com o id do pedido
  loop a cada 60 s, até 90 min
    N->>F: status da execução
  end
  F-->>N: resultado (anonimizado, retido ou falhou)
  N->>S: conferir a tabela de execuções de exclusão
  N->>T: resposta ao titular e status concluído
```

## Sequência de um pedido retido

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(224,242,254) Atendimento
    participant T as Sistema de tickets
  end
  box rgb(220,252,231) Automação
    participant N as n8n
  end
  box rgb(254,243,199) Warehouse e estado
    participant S as Snowflake (leitura)
    participant P as Planilha
  end
  box rgb(204,251,241) Registro
    participant C as Slack
  end
  T->>N: ticket LGPD (webhook)
  N->>C: abre a thread do pedido
  N->>S: frescor da dimensão
  S-->>N: carregada há menos de 48 h
  N->>S: decisão por hash
  S-->>N: retido, com motivo e data até quando
  N->>C: motivo na thread
  N->>P: linha marcada como retida
  N->>T: resposta ao titular e status concluído
  Note over N: nada alterado, nada registrado no CRM
```

## Sequência de uma parada e do reprocesso

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(220,252,231) Automação
    participant N as n8n
  end
  box rgb(245,245,244) Origem
    participant A as API de contas
  end
  box rgb(204,251,241) Registro
    participant C as Slack
    participant P as Planilha
  end
  box rgb(224,242,254) Time de dados
    participant O as Operador
  end
  N->>A: anonimizar conta
  A-->>N: erro técnico (por exemplo, timeout)
  N->>C: alerta na thread, com menção ao time dono
  N->>P: pedido marcado como parado
  Note over N: BigQuery, registro no CRM e DAG não rodam
  O->>C: corrige a causa e menciona o bot com reprocessar
  C->>N: Slack Trigger (menção)
  N->>C: lê as mensagens da thread
  N->>N: reconstrói o pedido e volta à etapa 1
  Note over N: etapas destrutivas idempotentes: o que já foi feito não se repete
```

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph g_ext["Serviços SaaS fora da AWS   "]
    SLK["Slack"]
    GSH["Google Sheets"]
    GCP[("BigQuery: data lake legado")]
    SNW[("Snowflake: Dataverse")]
  end
  subgraph AWS["AWS   "]
    subgraph EKS["Amazon EKS: cluster de dados   "]
      N8N["n8n self-hosted em modo fila: main e workers"]
      AFL["Airflow 3: API server e workers"]
      ESO["ExternalSecret"]
    end
    LMB["AWS Lambda: rota de pedido LGPD"]
    GW["Gateway HTTP do CRM"]
    AUR[("Aurora PostgreSQL do CRM")]
    SM["AWS Secrets Manager: segredo HMAC"]
  end
  subgraph g_seg["Segredos e entrega   "]
    VLT["Vault: senha do usuário do Airflow"]
    ARGO["Argo CD"]
  end
  subgraph PRD["Produção de outros times   "]
    APIC["API da plataforma de contas"]
    TKT["Sistema de tickets"]
  end
  TKT -->|webhook| N8N
  SLK <-->|"eventos e mensagens"| N8N
  N8N --> GSH
  N8N -->|"SELECT por hash"| SNW
  N8N -->|"lookup e DML"| GCP
  N8N -->|"DELETE por conta"| APIC
  N8N -->|"POST assinado"| GW --> LMB --> AUR
  LMB -.-> SM
  N8N -->|"endereço interno do cluster"| AFL
  AFL -->|procedures| SNW
  AFL -->|"lê o hash do pedido"| AUR
  VLT --> ESO --> AFL
  ARGO --> AFL
  class SLK,TKT canal
  class N8N app
  class GSH,GCP,SNW,AUR dados
  class AFL,LMB,GW,ARGO infra
  class ESO,SM,VLT seg
  class APIC ext
  style g_ext fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style EKS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style g_seg fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style PRD fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

## Pontos de entrada

| Gatilho | Para quê |
|---|---|
| Webhook do ticket | Pedido novo. O path é o mesmo das versões anteriores, para que o sistema de tickets não precise mudar nada na virada |
| Slack Trigger (menção ao bot) | Retomada de qualquer parada. A menção numa thread monta um payload sintético e o pedido roda inteiro de novo |

As versões anteriores tinham um terceiro gatilho, o callback do warehouse legado. Na versão integrada ele saiu: o
acompanhamento passou a ser feito pela API do Airflow.

## Decisões estruturais

1. **Um workflow com vários gatilhos**, em vez de fluxos que se chamam. Cada gatilho inicia uma execução
   independente, e o processo inteiro cabe num canvas só.
2. **Ordem pensada para o irreversível ficar por último**: retenção → API de contas → BigQuery → registro no CRM →
   retenção de novo → DAG. A API de contas tem trava própria de retenção e funciona como a segunda trava antes de
   qualquer outra alteração. O registro no CRM é o último passo antes da DAG porque bloqueia a comunicação e põe o
   pedido na fila permanente da varredura semanal.
3. **O hash oficial é o do banco.** O n8n calcula um hash provisório para a primeira checagem, mas a rota do CRM
   devolve o hash calculado no banco. O fluxo confere que os dois são iguais antes de disparar a DAG. Isso evita
   divergência em casos de borda, como um espaço não separável que o `trim()` do JavaScript remove e o `btrim` do
   Postgres não.
4. **A DAG recebe o id do pedido, nunca o e-mail nem o hash.** Ela lê o hash no banco do CRM e refaz a retenção por
   dentro. Nem uma credencial comprometida nem um erro de lógica no n8n conseguem mandar anonimizar uma pessoa
   arbitrária, e o hash não fica gravado nos parâmetros nem na tela do Airflow.
5. **Execução em linha.** O n8n roda com a ordem de execução v1, que termina um ramo inteiro antes de começar outro.
   Ramos paralelos longos fariam a escrita "atrasada" de um ramo sobrescrever a planilha ou o ticket no fim. Por isso
   a planilha inicial e os avisos ficam em linha, e o validador reprova ramos paralelos novos.
6. **Um ralo único de alertas.** Toda parada converge para o mesmo trio de nós: monta o motivo, posta na thread com
   menção e marca a planilha como parada. Nada destrutivo roda depois de um alerta.
7. **Reprocesso do início.** Retomar não continua de onde parou: reprocessa o pedido inteiro. As etapas destrutivas
   são idempotentes, e reprocessar do zero protege contra dado que voltou pelas cargas enquanto o caso esperava.

## Organização do canvas

O builder posiciona os nós em faixas, uma por etapa, da esquerda para a direita, cada uma dentro de uma nota que
explica o que a etapa faz. Alertas e reprocesso ficam numa faixa abaixo. Nó novo sem etapa faz o builder parar.

| Faixa | Etapa |
|---|---|
| 1 | Entrada do ticket |
| 2 | Thread no Slack e hash do e-mail |
| 3 | Retenção, 1ª checagem |
| 4 | Retido: responde e fecha o ticket |
| 5 | API de contas (2ª trava, antes de qualquer alteração) |
| 6 | BigQuery, só nas tabelas permitidas |
| 7 | Registro do pedido no Zé Spot |
| 8 | Retenção, 2ª checagem |
| 9 | Anonimização na Dataverse (DAG do Airflow) |
| 10 | Conferência e fechamento |
| — | Alertas (parada segura) e reprocesso |

O detalhamento de cada etapa está em [10-etapas-do-fluxo.md](10-etapas-do-fluxo.md).

## Composição do workflow

Contagem do JSON da versão integrada: **131 nós** (118 de lógica e 13 notas de documentação) e **140 conexões**.

| Tipo de nó | Quantidade |
|---|---|
| Code (JavaScript) | 37 |
| IF | 27 |
| HTTP Request | 16 |
| Slack | 10 |
| Google Sheets | 6 |
| Snowflake (só `SELECT`) | 5 |
| Set | 4 |
| BigQuery | 3 |
| Wait | 3 |
| No Operation | 3 |
| Crypto (hash e HMAC) | 2 |
| Webhook e Slack Trigger | 2 |
