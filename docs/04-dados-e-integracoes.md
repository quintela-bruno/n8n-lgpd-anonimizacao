# 04 · Dados e integrações

Retrato de novembro de 2026. Nenhum nome real de projeto, conta, tabela de outro time ou endpoint aparece aqui; os
objetos são descritos pela função.

## O que o fluxo lê e escreve em cada sistema

| Sistema | Lê | Escreve | Como |
|---|---|---|---|
| Sistema de tickets | Texto do ticket, atividades | Atividades (mensagens ao titular) e status | API REST com autenticação por header |
| Snowflake (Dataverse) | Decisão de retenção por hash; frescor da dimensão; execuções de exclusão | **Nada** | Papel de leitura dedicado, warehouse de BI, 5 nós só com `SELECT` |
| API da plataforma de contas | Relatório por serviço | Anonimiza conta, identidade e perfil (efeito na origem) | Uma chamada `DELETE` por id de conta, credencial Header Auth |
| BigQuery (data lake legado) | Ids de conta por e-mail; nomes das tabelas onde o e-mail aparece | `UPDATE` do e-mail em famílias de tabelas permitidas | Credencial de serviço, lista fechada |
| Zé Spot (CRM) | Resposta da rota | Pedido LGPD (só hash) e bloqueio do contato | Rota HTTP autenticada por HMAC |
| Airflow | Status da execução e resultado | Uma execução da DAG sob demanda | API REST v2 do Airflow 3 |
| Slack | Mensagens da thread (no reprocesso) | Mensagens na thread do pedido | App do bot, credencial do n8n |
| Google Sheets | — | Uma linha de estado por pedido | Credencial OAuth do n8n |

## Modelo de dados envolvido

### Pedido de exclusão no CRM

Tabela só de inserção no banco do Zé Spot. Guarda o id do pedido, a data de recebimento, o **hash** do e-mail
(`hex(sha256(lower(btrim(email))))`), o contato quando existe, o canal e a referência de origem. O e-mail em claro
não é gravado. A plataforma de dados ingere essa tabela todo dia para a camada bruta.

### Dimensão de retenção (dbt)

Modelo dbt no schema de PII da Dataverse, com **um hash por linha** e a decisão do dia:

| Coluna (função) | Conteúdo |
|---|---|
| hash do e-mail | SHA-256 em hexadecimal minúsculo |
| retido? | verdadeiro ou falso |
| motivo | tipo de vínculo que retém |
| unidade de negócio | a que reteve |
| retido até | último fim de contrato + 5 anos, quando se aplica |
| contratos casados | quantos contratos sustentaram a decisão |
| carregado em | hora da carga, usada pela trava de frescor |

A tabela de fatos de pedidos de exclusão da plataforma passou a ler dessa dimensão, para a regra de retenção existir
**num lugar só**. O n8n lê uma visão dela, publicada para o seu papel de leitura.

Regra, em termos gerais: contratos ativos ou encerrados há menos de cinco anos são retidos por obrigação legal, e
algumas categorias de vínculo têm retenção própria. Sem linha para o hash, não há contrato e a pessoa não fica retida.

### Execuções de exclusão

Tabela operacional da plataforma, uma linha por objeto tocado numa execução: objeto, caminho, tipo, linhas
encontradas, linhas alteradas e hora. O tipo "erro" marca um objeto que falhou. É o que o n8n usa para conferir o
resultado antes de fechar o ticket.

### Planilha de controle

Uma linha por pedido, com data, status, etapa, saída, canal e thread do Slack, link do ticket e marca de confirmação.
A linha é casada pelo **link do ticket**, único por pedido, para que dois pedidos da mesma pessoa tenham estados
independentes.

## Pseudonimização: o que cada sistema grava no lugar do dado

| Onde | Valor gravado |
|---|---|
| Dataverse (rotina da plataforma) | Pseudônimo por hash no lugar de e-mail, telefone e nome; depois o Time Travel das tabelas tocadas é zerado |
| Data lake legado (DML do fluxo) | Endereço institucional fixo no lugar do e-mail |
| Plataforma de contas (API do time dono) | E-mail da conta trocado por um endereço anonimizado |

## Pipeline do pedido na plataforma de dados

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph FON["Fontes   "]
    ZS["Rota do Zé Spot"]
    REQ[("Pedidos LGPD no banco do<br/>CRM, só hash")]
  end
  subgraph TRF["Transformação na plataforma   "]
    LAKE[("Camada bruta")]
    STG["staging dbt"]
    DIM["Dimensão de retenção por<br/>hash"]
    FCT["Fato de pedidos de<br/>exclusão"]
  end
  subgraph ANO["Anonimização   "]
    DAG["DAG sob demanda"]
    WEEK["Varredura semanal da<br/>plataforma"]
    PROC["Procedures de<br/>anonimização: bruta,<br/>transformação e<br/>analítica"]
  end
  subgraph DST["Destino e conferência   "]
    RUNS[("Execuções de exclusão")]
    N8N["n8n"]
  end
  ZS --> REQ
  REQ -- "ingestão diária" --> LAKE
  LAKE --> STG --> FCT
  DIM --> FCT
  N8N -- "id do pedido" --> DAG
  DAG -- "relê o hash e a retenção" --> REQ
  DAG --> PROC
  FCT --> WEEK --> PROC
  PROC --> RUNS
  RUNS -- "conferência" --> N8N
  class N8N app
  class REQ,LAKE,STG,DIM,FCT,RUNS dados
  class DAG,WEEK infra
  class ZS ext
  class PROC destaque
  style FON fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style TRF fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style ANO fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style DST fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **Na hora:** a DAG sob demanda anonimiza só aquele pedido, com as mesmas procedures da varredura, e publica o
  resultado.
- **Toda semana:** a varredura da plataforma repete todos os pedidos não retidos, sem prazo, para pegar o dado que
  volta pelas cargas depois da primeira passagem.
- As duas compartilham um pool do Airflow com uma vaga só e um módulo comum de código, para que a regra e a execução
  sejam as mesmas.

## Contratos de integração

### Rota de pedido LGPD do Zé Spot

| Item | Contrato |
|---|---|
| Método | `POST`, sem CORS, com limite de taxa na rota |
| Autenticação | Assinatura HMAC-SHA256 sobre o timestamp e o corpo cru, enviada em headers, com janela de tempo curta contra replay |
| Corpo | e-mail, canal (lista fechada) e referência do ticket (até 100 caracteres, sem espaço e sem `@`); qualquer outra chave é recusada |
| Resposta de sucesso | id do pedido, hash do e-mail calculado no banco, contato encontrado, bloqueado (relido do banco, não presumido) e duplicado |
| Idempotência | Mesmo hash em 24 h devolve o pedido existente com "duplicado" e não grava outra linha |
| Erros | Assinatura inválida: não repete. Timestamp vencido: reassina e repete. 400, 413, 415 e 422: não repete, alerta. 500 e 503: repete com espera crescente |
| Privacidade | A rota nunca registra o e-mail em log e não cria contato para quem ainda não existe no CRM |

Um detalhe que custaria caro se passasse: o nó HTTP do n8n em modo JSON reserializa o corpo, e a assinatura deixa
de bater. O corpo vai em modo raw, com a mesma string que foi assinada, e o validador confere isso.

### API do Airflow

1. `POST` de autenticação com o usuário de serviço do n8n, que devolve um token válido por 24 h. O fluxo pede um por
   execução.
2. `POST` de criação de execução da DAG sob demanda, com um id de execução rastreável (prefixo do n8n, id do pedido e
   carimbo de hora de São Paulo) e o id do pedido nos parâmetros. Um id que não seja UUID volta 400.
3. `GET` do status até sucesso ou falha.
4. `GET` do resultado publicado pela tarefa de exclusão: status (anonimizado, retido ou falhou), motivo (pessoa
   retida, pedido inválido ou não encontrado, retenção indisponível, falha na exclusão, falha no resumo, erro
   inesperado), a decisão de retenção, o id da execução de exclusão e as contagens. O resultado existe também quando
   a execução falha.

### API de anonimização da plataforma de contas

| Resposta | Significado | O que o fluxo faz |
|---|---|---|
| Sucesso | conta, identidade e perfil anonimizados | segue |
| Sucesso com aviso | conta anonimizada; algum serviço externo falhou de forma não bloqueante | segue e registra o aviso na conclusão |
| Recusa por contrato ativo ou categoria protegida | o sistema de contas reteve a pessoa | **para tudo**; responde o ticket como retido e não registra nada |
| Erro técnico (autenticação, 5xx, timeout) | falha | alerta com menção ao time dono; ticket aberto; para antes do BigQuery, do registro e da DAG |

O fluxo decide pelo identificador estável da resposta e pelo motivo estruturado da recusa, nunca só pelo texto da
mensagem. Cada serviço vem com um status (`succeeded`, `warning`, `failed`, `skipped`), e um `failed` cuja causa é
"não encontrado" conta como "sem dados a anonimizar", enquanto `skipped` continua não resolvido.

## Volume e tempos

| Medida | Ordem de grandeza |
|---|---|
| Pedidos | dezenas por trimestre; cerca de 1 em cada 3 termina na checagem de retenção |
| Resposta a quem fica retido | segundos |
| Anonimização no warehouse legado (versões anteriores) | cerca de 1 h por pedido, com resposta por callback |
| DAG sob demanda (versão integrada) | estimada em minutos; o fluxo espera até 90 min |
| Repetição | toda semana, para todo pedido não retido |
