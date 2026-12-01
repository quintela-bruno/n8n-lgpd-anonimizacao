# 12 · Evolução e migração

Retrato de novembro de 2026. O processo passou por três formas: três fluxos assíncronos, um fluxo unificado e uma
versão integrada à nova plataforma de dados. Cada passagem tem um motivo concreto.

## Linha do tempo

| Quando | Marco |
|---|---|
| Janeiro e fevereiro de 2026 | O Bruno cria os três fluxos originais |
| Fim de julho de 2026 | Levantamento: leitura dos fluxos publicados, em modo leitura, e documentação do que de fato roda; plano da etapa automática na plataforma de contas e decisão pelo workflow único. Na mesma semana: builder, validador e testes simulados, import no n8n como workflow novo e desativado, homologação com pin data e primeiro teste real, com o alinhamento de permissões da procedure do warehouse legado. Reformulação do caso com dados no sistema acadêmico, reprocesso na retomada, thread única e mensagens enxutas |
| Agosto de 2026 | Cinco refinamentos a partir de casos reais em produção; manual técnico de manutenção |
| Novembro de 2026 | Análise da nova plataforma de dados, plano da versão integrada e análise de riscos; em dois dias, construção das peças externas por PR (rota do CRM, dimensão de retenção, DAG sob demanda, papel de leitura, acesso à API do Airflow) e do fluxo integrado; versão integrada em produção e versão unificada desativada |

## Versão 0 · Três fluxos assíncronos (até julho de 2026)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  subgraph F1["Fluxo 1: recebimento e triagem   "]
    W1["Webhook do ticket"] --> C1["Retenção no warehouse legado"]
    C1 -->|retido| R1["Responde e fecha o ticket"]
    C1 -->|"pode excluir"| B1["Lookup no data lake"]
    B1 -->|"nada encontrado"| D1["Exclusão direta no warehouse"]
    B1 -->|"achou"| S1["Posta no Slack e abre a thread"]
    B1 -->|"sistema acadêmico"| A1["Alerta e fim"]
    S1 --> M1["DML no data lake"]
  end
  subgraph F2["Fluxo 2: confirmação humana   "]
    T2["Menção ao bot na thread"] --> D2["Exclusão no warehouse"]
  end
  subgraph F3["Fluxo 3: conclusão   "]
    W3["Callback do warehouse"] --> E3{"Erro?"}
    E3 -->|"não"| OK3["Planilha, thread e ticket concluído"]
    E3 -->|sim| AL3["Alerta; ticket aberto"]
  end
  S1 -. "pessoa anonimiza conta, identidade e perfil à mão e confirma" .-> T2
  D1 -. "callback em cerca de 1 a 2 h" .-> W3
  D2 -. "callback em cerca de 1 a 2 h" .-> W3
  class W1,R1,T2,OK3 canal
  class W3,E3 app
  class C1,B1,D1,M1,D2 dados
  class S1,A1,AL3 obs
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  style F1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style F2 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style F3 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
```

- **Composição:** 41, 10 e 20 nós (com notas), ligados por estado externo: o callback do warehouse, a menção no Slack
  e uma planilha casada pelo e-mail.
- **A etapa humana:** o time dono da plataforma de contas anonimizava a conta, a identidade e o perfil do aluno e
  confirmava na thread. Só então alguém mencionava o bot para disparar a exclusão no warehouse.
- **Caso com dados no sistema acadêmico da graduação:** o fluxo encaminhava o caso ao time responsável por alerta.

## Versão 1 · Fluxo unificado (julho a novembro de 2026)

**Por que mudar:** a plataforma de contas passou a oferecer uma API que faz a etapa que era manual. Com ela, o fluxo de
confirmação perdia a razão de existir, e manter três fluxos não fazia mais sentido.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  W["Webhook do ticket"] --> C{"Retenção no warehouse legado"}
  C -->|retido| R["Responde e fecha o ticket"]
  C -->|"pode excluir"| B["Lookup no data lake"]
  B -->|"nada encontrado"| D["Exclusão no warehouse"]
  B -->|achou| RP{"É reprocesso?"}
  RP -->|"não"| S["Thread única: diagnóstico e alerta, se houver dado no sistema acadêmico"]
  RP -->|sim| RV["Revalidação na mesma thread"]
  S --> M["DML no data lake"]
  RV --> M
  M --> API["API de contas: uma chamada por conta, com retentativa"]
  API -->|"falha"| H["Menção ao time dono e espera"]
  API -->|ok| L{"Caso do sistema acadêmico?"}
  L -->|sim| H2["Espera o time responsável"]
  L -->|"não"| D
  D -. "callback" .-> CB["Webhook de callback"]
  CB --> F{"Erro?"}
  F -->|"não"| OK["Planilha, thread e ticket concluído"]
  F -->|sim| AL["Alerta; ticket aberto"]
  MS["Menção ao bot na thread"] -->|reprocesso| C
  class W,R,MS,OK canal
  class C,RP,L,CB,F app
  class B,D,M dados
  class S,RV,H,H2,AL obs
  class API ext
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

**Como a migração foi feita:**

1. **Builder.** Um script mesclou os três exports, resolveu colisões de nome e acrescentou os nós novos da etapa da
   API. A paridade dos 71 nós herdados foi conferida byte a byte contra os originais; a única diferença era o canal de
   teste.
2. **Credenciais reatribuídas** por tipo, porque o export pelo MCP não as traz, e conferidas na interface.
3. **Import como workflow novo e desativado**, com os três originais intactos para rollback.
4. **Homologação com pin data**: 8 de 8 cenários, depois 11 de 11. A homologação ajustou, antes da produção, o
   texto de uma mensagem e a passagem do id do ticket para a rota do sistema acadêmico, e motivou uma blindagem: se a
   API devolver menos respostas que contas chamadas, é erro explícito.
5. **Primeiro teste real**: alinhou dono e permissões da procedure de exclusão do warehouse legado, que roda com os
   direitos do dono, e fixou o padrão de recriar procedures copiando as permissões.
6. **Reformulação** no mesmo dia: o caso do sistema acadêmico deixou de ser terminal (o fluxo faz todo o automatizável
   antes de esperar), a retomada passou a reprocessar do início, a thread ficou única e as mensagens de "vou começar"
   saíram.
7. **Refinamentos de operação** (agosto de 2026), a partir de casos reais: reprocesso pelo id da conta, leitura
   completa da thread, consolidação das respostas por desfecho, palavra de ação como palavra inteira, limpeza de
   formatação no nome, avisos de serviços externos preservados e roteamento por campo para a API de perfil.

**Resultado:** cerca de 115 nós em um workflow, com três gatilhos (ticket, menção e callback). A anonimização na
plataforma de contas passou a ser automática e a thread passou a ser log de auditoria.

## Versão 2 · Integrada à nova plataforma de dados (desde novembro de 2026)

**Por que mudar:** o warehouse legado estava sendo desligado, e a nova plataforma tinha regras que pediam outro
desenho (um escritor por banco, retenção num lugar só, nenhum e-mail em claro no SQL, agendamento só pelo Airflow). A
plataforma também já tinha uma rotina de anonimização e uma varredura semanal. O fluxo deixou de executar a exclusão e
passou a orquestrar.

**O que mudou, em números** (relatório do builder sobre o export da versão 1):

| Mudança | Quantidade | Exemplos |
|---|---|---|
| Removidos | 61 (43 nós e 18 notas) | Retenção e exclusão no warehouse legado; ramo do callback; caso do sistema acadêmico e revalidação; busca por CPF; auditoria da menção que casava por e-mail |
| Novos | 65 (64 nós e 1 nota) | Configuração central; thread no início; hash provisório; duas checagens de frescor e retenção; classificação da API de contas; registro assinado no CRM; laço da DAG; conferência; ralo de alertas |
| Alterados | 26 | Autenticação da API de contas pelo cofre de credenciais; lookup restrito à lista fechada; planilha casada pelo link; textos ao titular sem jargão |
| Herdados sem mudança | 28 | Entrada do ticket, extração, DML, busca de conta e retentativa da API, nós do sistema de tickets, reprocesso |

**Peças construídas fora do n8n**, por PR nos repositórios dos donos, cada uma com o processo do repositório:

| Peça | Onde |
|---|---|
| Rota autenticada de pedido LGPD (Lambda e função no banco) | Zé Spot |
| Dimensão de retenção por hash (dbt), com a tabela de fatos de pedidos lendo dela | Dataverse |
| DAG de exclusão sob demanda, com módulo comum à varredura semanal e pool de uma vaga | Dataverse |
| Papel de leitura dedicado ao n8n (menor privilégio) | Dataverse |
| Usuário de serviço na API do Airflow, com papel restrito à DAG, e senha no Vault | Dataverse |

**Composição final:** 131 nós (118 de lógica e 13 notas), 140 conexões, dois gatilhos (ticket e menção). O callback
saiu: o acompanhamento passou a ser feito pela API do Airflow.

## Comparação

| | Versão 0 | Versão 1 | Versão 2 |
|---|---|---|---|
| Workflows | 3 | 1 | 1 |
| Gatilhos | 3, um por fluxo | 3 no mesmo fluxo | 2 |
| Anonimização na plataforma de contas | Manual, por outro time | API, automática | API, automática e antes de qualquer outra alteração |
| Papel do n8n no warehouse | Executa a procedure | Executa a procedure | Só lê; a plataforma anonimiza |
| Retenção | Procedure no warehouse legado | Igual | Dimensão por hash, duas checagens com frescor, mais uma dentro da DAG |
| Registro do pedido | Planilha | Planilha | Rota autenticada do CRM, idempotente, mais a planilha |
| Repetição para dado que volta | Rotina semanal com janela curta | Igual | Varredura semanal da plataforma, para todo pedido não retido |
| Ação humana | Etapa da plataforma de contas | Só em exceção ou sem automação | Só em exceção |
| Thread no Slack | Ponto de ação | Log de auditoria | Log de auditoria, aberta para todo pedido |
| Engenharia | Fluxos construídos no editor | Builder, validador, simulações, pin data | Builder, validador com travas de caminho, mutações, simulações, conectividade |

## Por que não reescrever do zero

Nas duas migrações, o builder partiu do export do fluxo em produção. Isso preservou o que já funcionava (entrada do
ticket, extração, DML, retentativa da API, reprocesso), deixou cada mudança explicada num relatório e permitiu provar
a paridade dos nós herdados. A versão nova sempre entrou como workflow separado e desativado, com a anterior guardada
para rollback.
