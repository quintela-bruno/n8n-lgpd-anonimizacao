# 05 · Infraestrutura e deploy

Retrato de novembro de 2026.

## Onde cada peça roda

| Peça | Hospedagem | Observação |
|---|---|---|
| Workflow LGPD | Instância self-hosted do n8n do time de dados, em modo fila (ver `n8n-queue-mode-eks` neste portfólio) | O laço de espera da DAG usa nós Wait de 60 s mantidos em memória no worker; a execução pode durar perto de 2 h, o que exige um timeout de execução compatível |
| Dimensão de retenção | Modelo dbt, construído pelo build diário da Dataverse no Snowflake | Ver `dataverse-plataforma-de-dados` neste portfólio |
| DAG sob demanda | Airflow 3 da Dataverse, no mesmo cluster Kubernetes (Amazon EKS) | Sem agenda: roda só quando o n8n chama. O n8n alcança a API do Airflow por endereço interno do cluster |
| Usuário de serviço do Airflow | Criado pelo job de inicialização do Airflow, com um papel que só pode disparar e ler essa DAG | Senha no Vault, entregue ao cluster por ExternalSecret e sincronizada pelo Argo CD |
| Rota de pedido LGPD | AWS Lambda atrás do gateway HTTP do Zé Spot, mais uma função SQL no banco Aurora do CRM | Segredo HMAC próprio da rota no AWS Secrets Manager; alarmes criados no deploy |
| Papel de leitura do n8n | Snowflake da Dataverse, com warehouse de BI | DDL numerado e versionado no repositório da plataforma |

Implantação das peças em produção:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph EKS["Amazon EKS: cluster de dados   "]
    N8N["n8n em modo fila: workflow LGPD"]
    AFL["Airflow 3: DAG sob demanda, sem agenda"]
    ESO["ExternalSecret: usuário de serviço do Airflow"]
  end
  subgraph CRM["Zé Spot na AWS   "]
    GW["Gateway HTTP"]
    LMB["AWS Lambda: rota de pedido LGPD"]
    AUR[("Aurora PostgreSQL: função SQL do pedido")]
    SM["Secrets Manager: segredo HMAC"]
    ALM["Alarmes criados no deploy"]
  end
  subgraph SNF["Snowflake da Dataverse   "]
    RDR["Papel de leitura do n8n, warehouse de BI"]
    DIM[("Dimensão de retenção, build diário do dbt")]
  end
  subgraph ENT["Segredos e entrega   "]
    VLT["Vault: senha do usuário do Airflow"]
    ARGO["Argo CD"]
  end
  N8N -->|"endereço interno do cluster"| AFL
  N8N -->|"POST assinado"| GW --> LMB --> AUR
  SM -.-> LMB
  ALM -.-> LMB
  N8N -->|"SELECT"| RDR --> DIM
  VLT --> ESO --> AFL
  ARGO -.->|"sincroniza"| ESO
  class N8N destaque
  class AUR,DIM dados
  class AFL,GW,LMB,ARGO infra
  class ESO,SM,VLT,RDR seg
  class ALM obs
  style EKS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style CRM fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style SNF fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style ENT fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Deploy do workflow n8n

O workflow nunca é editado à mão no editor de produção. O caminho é sempre este:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  EXP["Export do workflow atual (MCP do n8n, só leitura)"] --> BLD["Builder em Python gera o JSON"]
  BLD --> VAL["Validador estrutural: 0 erro"]
  VAL --> MUT["Teste do validador por mutações"]
  MUT --> SIM["Testes simulados dos nós de código (Node.js)"]
  SIM --> OK{"OK explícito do Bruno?"}
  OK -->|"não"| BLD
  OK -->|sim| PLAN["Sync: mostra o plano (diff por nó)"]
  PLAN --> APL["Sync --aplicar: backup, lotes de 100 operações, releitura"]
  APL --> PUB["Publicar a versão no n8n"]
  PUB --> CHK{"versão ativa = rascunho?"}
  CHK -->|"não"| PUB
  CHK -->|sim| PROD["Produção"]
  class OK canal
  class EXP,BLD app
  class PLAN,APL,PUB infra
  class VAL,MUT,SIM,CHK obs
  class PROD destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

**Detalhes que importam:**

- **Builder determinístico.** Ids herdados vêm do export; ids novos são `uuid5` do nome do nó. Duas execuções geram
  o mesmo arquivo byte a byte. O builder também grava um relatório com cada nó removido, novo ou alterado e o motivo.
- **Sync por diff de nome.** Nós que continuam mantêm o id e o webhookId, e por isso os endereços dos webhooks e do
  Slack Trigger não mudam. Sem a flag de aplicar, o script só imprime o plano. Ele faz backup do workflow antes de
  mexer, envia em lotes de 100 operações, relê o resultado no fim e **recusa** mexer em um fluxo ativo.
- **Rascunho e versão publicada.** Esta instância do n8n guarda duas versões de cada workflow: o rascunho, que é o
  que se edita, e a versão publicada, que é a que os webhooks executam. Atualizar pelo MCP muda só o rascunho. A regra
  operacional virou: nada chega à produção sem publicar e sem conferir que o id da versão ativa é igual ao do rascunho.
- **Endereço do Slack Trigger preservado.** O app do Slack tem uma única URL de eventos, derivada do webhookId do nó.
  O builder reaproveita o mesmo webhookId entre versões, e a virada e o rollback não exigem mexer no app.

## Deploy das peças externas

Cada peça seguiu o processo do próprio repositório: spec, teste antes do código, commit num branch próprio em uma
worktree separada e a esteira de PR do repositório. Push, PR, migration, DDL, segredos e deploy foram passos separados, cada
um com OK explícito.

| Peça | Como foi para produção |
|---|---|
| Rota do Zé Spot | Script de deploy que só imprime os comandos, a menos que uma variável de aplicação seja ligada. Ordem: criar segredo, função e alarmes e rodar o smoke (401 sem assinatura, 422 com assinatura e e-mail inválido) **antes** do merge; merge, com o CD aplicando a migration e publicando o código; smoke de escrita com um e-mail de teste; criação da rota no gateway; segredo guardado no cofre do n8n |
| Dimensão, DAG, papel de leitura e acesso ao Airflow | PR na Dataverse pela fila de merge (com os checks do repositório); primeiro build do dbt cria a dimensão; DDL do papel de leitura aplicado em seguida, com a credencial do n8n trocada para o papel novo e o warehouse de BI; segredo no Vault e ExternalSecret; sync do Argo CD cria o pool, o papel e o usuário |

## Ambientes e testes de conectividade

- **Canal de testes no Slack** e workflows **desativados** para homologação.
- **Pin data** no n8n: o workflow roda de verdade, mas todo nó que fala com o mundo recebe uma saída fixa. Sem
  efeito colateral e sem precisar ativar o fluxo.
- **Fluxos temporários** dentro do n8n para provar cada conexão antes da virada, arquivados depois: leitura no
  Snowflake com o papel novo, assinatura HMAC contra a rota (resposta 422 esperada para corpo inválido), token e
  leitura de DAG no Airflow e as mensagens do Slack.

## Virada e rollback

| Momento | O que acontece |
|---|---|
| Virada da versão unificada (julho e agosto de 2026) | Os três fluxos antigos são desativados e o unificado é ativado na mesma janela. Os paths de webhook são os mesmos, e o n8n não permite dois fluxos ativos com o mesmo path |
| Virada da versão integrada (novembro de 2026) | O fluxo unificado é desativado e o integrado assume o mesmo path do ticket e o mesmo webhookId do Slack Trigger |
| Rollback | O inverso: desativar o novo e reativar o anterior. Os fluxos antigos ficam guardados, desativados e com cópia local |

Callbacks "em voo" de pedidos iniciados antes de uma troca caem no fluxo novo, que tem o ramo equivalente. Esse ponto
foi considerado no plano da primeira virada.
