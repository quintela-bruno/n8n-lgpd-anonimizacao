# 11 · Análise de riscos

Retrato de novembro de 2026. Antes de construir a versão integrada, o desenho proposto foi relido do ponto de vista de
quem procura onde ele pode errar, no estilo "advogado do diabo". Este documento descreve o método, as categorias de
risco e as travas que saíram dele.

## A regra de ouro

> O fluxo **nunca** pode anonimizar quem não pode ser anonimizado. Na dúvida, **retém** e chama uma pessoa.

Anonimizar é irreversível: a conta de login perde o e-mail, o CRM bloqueia a comunicação e o dado analítico vira
pseudônimo. Reter por engano tem conserto (a pessoa pede de novo e uma pessoa revisa); anonimizar por engano não tem.
A análise inteira é assimétrica por causa disso.

## O método

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  A["Desenho proposto"] --> B["Rastrear o que cada chamada altera de fato"]
  B --> C["Testar a regra nova contra a anterior com dados reais, só por hash"]
  C --> D["Listar cenários de erro e classificar a severidade"]
  D --> E["Para cada cenário, uma trava e onde ela vive"]
  E --> F["Condições mensuráveis para ligar"]
  F --> G["Validador que prova as travas no JSON"]
  class A,B app
  class C dados
  class D,E seg
  class F obs
  class G destaque
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### 1. Rastrear o que cada chamada altera de fato

Não bastou ler o contrato das APIs. A análise seguiu a cadeia de chamadas no código-fonte dos sistemas envolvidos,
em modo leitura, para responder: o que essa chamada apaga, em quais sistemas, e que trava própria ela já tem?

O que isso revelou e como mudou o desenho:

- a API de contas tem uma **trava própria de retenção** sobre contratos, com uma regra diferente da regra da
  plataforma de dados. Há casos que uma retém e a outra libera;
- por isso a API passou a rodar **antes** de qualquer outra alteração, como segunda trava. Se ela recusar, o fluxo
  responde "retido" e nada mais é tocado. A regra mais protetora das duas sempre vence;
- a resposta da API passou a ser classificada por um motivo estruturado (contrato ativo ou categoria protegida), e não
  só pelo texto, para distinguir "retido" de "erro técnico".

### 2. Testar a regra nova contra a anterior

A pergunta: a regra de retenção da nova plataforma protege quem a regra anterior protegia?

- **Amostra:** 600 e-mails sorteados de cada grupo que a regra anterior retinha.
- **Privacidade do teste:** a regra nova foi aplicada só sobre o hash SHA-256 de `lower(trim(email))`. Nenhum e-mail
  saiu do Snowflake, e a amostra foi apagada no fim.
- **Resultado nas unidades de negócio do escopo:** **nenhuma divergência** em 1.800 casos, fora a diferença esperada
  por uma mudança de regra já decidida. Pela regra de três, com zero falhas em 600 casos, o limite superior da taxa de
  falha fica em torno de 0,5% por grupo.
- **Leitura honesta:** uma amostra não é garantia. A comparação completa, em todos os e-mails, ficou como
  verificação complementar.

O escopo da regra nova é o das unidades de negócio que estão na plataforma. Por isso o fluxo **isola o escopo pelo
sistema**: só toca em sistemas dessas unidades, e um validador garante isso.

### 3. Classificar a severidade

| Severidade | Definição |
|---|---|
| **Crítico** | Dano irreversível a quem não podia ser anonimizado |
| **Alto** | Dano real, mas contornável |
| **Médio** | Risco de processo ou de conformidade |

### 4. Uma trava por cenário

Os cenários foram agrupados em categorias. Para cada um, a análise registrou o risco, a severidade e a trava, e
**onde a trava vive** (no n8n, na plataforma, na rota do CRM, na API do time dono ou no validador). Trava que depende
de um único lugar é trava frágil.

## Categorias de risco e travas

| Categoria | Cenário típico | Severidade | Trava adotada | Onde vive |
|---|---|---|---|---|
| Dado de decisão desatualizado | O build do dia falhou e a dimensão de retenção está velha; "sem linha" vira falso "não fica" | Crítico | Trava de frescor: vazia ou com mais de 48 h, para | n8n (duas vezes) e DAG |
| Decisão que muda entre checar e agir | A pessoa comprou entre a primeira checagem e a ação | Crítico | Segunda checagem logo antes da DAG; a DAG ainda refaz por dentro | n8n e DAG |
| Divergência de normalização | O hash do n8n e o do banco diferem por um caractere de borda | Crítico | O hash oficial é o do banco; os dois têm de ser iguais | n8n |
| Alvo arbitrário | Erro de lógica ou credencial comprometida manda anonimizar qualquer pessoa | Crítico | DAG só aceita id de pedido formal, lê o hash no banco, refaz a retenção; papel do Airflow restrito a uma DAG | DAG e Airflow |
| Ação mais destrutiva sem trava própria | A anonimização da conta roda sem conferir contrato | Crítico | A API do time dono recusa conta com contrato ativo; o fluxo para tudo se ela recusar | API de contas e n8n |
| Porta de entrada fraca | Pedido registrado sem autenticação, ou registro que cria contato novo | Alto | Rota própria com HMAC e janela de tempo, que não cria contato; idempotente em 24 h | Rota do CRM |
| Escopo | O fluxo toca em sistema de uma unidade fora do escopo | Crítico | Isolamento por sistema; lista fechada de tabelas; validador barra datasets, credenciais e termos fora do escopo | n8n e validador |
| Falha no meio | A API de contas apagou e a DAG falhou, ou o contrário | Médio | Etapas idempotentes, estado por pedido, ticket só fecha com tudo confirmado, alerta e reprocesso | n8n |
| Ticket só com CPF | Sem e-mail, não há como checar retenção | Alto | Vai para tratamento manual; o fluxo não decide | n8n |
| Declaração maior que o feito | "Todos os seus dados foram apagados", quando o que houve foi pseudonimização e parte fica por obrigação legal | Médio | Texto exato do que foi feito e do que fica; "parcial" quando há pendência; revisão jurídica | n8n |
| PII em canal de operação | Dado pessoal além do necessário numa mensagem do Slack | Médio | CPF fora do Slack; mensagem-raiz mínima | n8n |
| Estado casado pela chave errada | Segundo pedido da mesma pessoa altera a linha do primeiro | Médio | Casar pelo link do ticket | n8n |
| Privilégio demais | Credencial com mais acesso que o necessário; segredo no JSON do fluxo | Alto | Papel só de leitura declarado por DDL; segredos no cofre de credenciais; validador barra segredo literal | Snowflake, n8n e validador |
| Mudança de comportamento por mudança de regra | A regra nova libera um grupo que a anterior retinha para sempre | Médio | Decisão consciente, registrada antes da virada | Processo |

**Avaliados e deixados como evolução:** checagem por várias chaves (ids de conta, além do e-mail); checagem adicional
da identidade do titular; espera de um dia (até o próximo build) antes da ação destrutiva; aprovação humana por
execução nas primeiras semanas.

## O fluxo com as travas

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  A["Pedido chega"] --> B{"Tem e-mail?"}
  B -->|"não, só CPF"| MAN["Tratamento manual"]
  B -->|sim| C{"Dimensão de retenção em dia?"}
  C -->|"não"| HOLD["Para e avisa; retoma depois"]
  C -->|sim| D{"Retido pela regra da plataforma?"}
  D -->|sim| RET["Responde o motivo; nada alterado"]
  D -->|"não"| P{"API de contas aceita?"}
  P -->|"recusa por contrato"| RET
  P -->|"erro técnico"| HOLD
  P -->|sim| Q["Data lake só nas tabelas permitidas"]
  Q --> Z["Registro autenticado no CRM"]
  Z --> V{"Hash igual e retenção de novo"}
  V -->|"diverge ou retido agora"| HOLD
  V -->|"não fica"| DAG["DAG por id de pedido, com retenção por dentro"]
  DAG --> OK["Confere e responde o que foi feito e o que fica"]
  class A,MAN,RET,OK canal
  class B,C,V app
  class Q dados
  class DAG infra
  class HOLD obs
  class P,Z ext
  class D destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Critérios para ligar

A análise termina em critérios mensuráveis, não em recomendações vagas:

| Condição | Como se mede |
|---|---|
| Comparação completa da regra de retenção | Zero casos "a regra anterior retém e a nova libera" fora das diferenças decididas |
| Modo sombra | O fluxo decide sem agir sobre pedidos reais e as decisões são comparadas |
| Testes de todos os cenários | Retidos de cada tipo, liberados, e-mail com erro de digitação, só CPF, dado velho, recusa da rota, falha da DAG, falha da API |
| Travas do lado dos donos | Rota que não cria contato; DAG por id de pedido; API que recusa contrato ativo |
| Isolamento de escopo | Conferido pelo validador no JSON |

Antes da virada foram atendidos o isolamento de escopo pelo validador, as travas do lado dos donos (rota e DAG), os
testes simulados de todos os cenários e os testes de conectividade dentro do n8n. A comparação completa da regra e o
modo sombra ficaram como verificações complementares, registradas na evolução.

## O que essa análise mudou no desenho

| Antes da análise | Depois |
|---|---|
| Retenção checada uma vez | Duas checagens, cada uma com trava de frescor, e uma terceira dentro da DAG |
| Pedido registrado por um formulário do CRM | Rota autenticada própria, que não cria contato |
| DAG disparada com o hash | DAG disparada com o id do pedido |
| API de contas depois do data lake | API de contas antes de qualquer alteração |
| Hash calculado só no n8n | Hash oficial do banco, conferido contra o provisório |
| Conteúdo da mensagem-raiz por conveniência | Conteúdo mínimo por privacidade: ticket, nome e e-mail na raiz; CPF fora |
| Escopo descrito em documento | Escopo provado por validador |
