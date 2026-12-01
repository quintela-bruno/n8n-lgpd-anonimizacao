# 10 · Etapas do fluxo

Retrato de novembro de 2026, versão integrada à nova plataforma de dados. Cada etapa corresponde a uma faixa do canvas
no n8n, com uma nota que a explica. Nenhuma query é reproduzida aqui; as consultas são descritas pelo que fazem.

## Mapa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  W["Ticket chega pelo webhook"] --> L{"É serviço de LGPD?"}
  L -->|"não"| X["Descarta, sem mensagem"]
  L -->|sim| D["① Extrai e-mail, nome e ticket"]
  ST["Menção ao bot na thread"] --> RP["Reconstrói o pedido a partir da thread"] --> D
  D --> T["② Abre a thread ou reusa a do reprocesso"]
  T --> E{"Tem e-mail válido?"}
  E -->|"não"| AL["Alerta: parada segura"]
  E -->|sim| H["Hash provisório SHA-256"]
  H --> F1{"③ Dimensão de retenção em dia?"}
  F1 -->|"não"| AL
  F1 -->|sim| R1{"Retido?"}
  R1 -->|sim| RT["④ Responde o motivo e conclui o ticket"]
  R1 -->|"não"| PG{"⑤ API de contas"}
  PG -->|"recusa por contrato ou categoria"| RT
  PG -->|"falha técnica"| AL
  PG -->|"OK, aviso ou não se aplica"| BQ["⑥ Data lake: lookup e DML permitido"]
  BQ --> ZS["⑦ Registro no CRM, assinado"]
  ZS -->|erro| AL
  ZS -->|ok| HR{"⑧ Hash da rota = provisório?"}
  HR -->|"não"| AL
  HR -->|sim| F2{"Frescor e retenção de novo"}
  F2 -->|"retido agora ou dado velho"| AL
  F2 -->|"não fica"| DAG["⑨ DAG sob demanda com o id do pedido"]
  DAG -->|"retido, falha ou sem resultado"| AL
  DAG -->|anonimizado| C{"⑩ Conferência objeto a objeto"}
  C -->|"erro ou zero linhas"| AL
  C -->|ok| OK["Resumo na thread, planilha e ticket concluído"]
  class W,ST,RT,OK canal
  class L,X,RP,D,T,E,HR,C app
  class BQ dados
  class DAG,F1 infra
  class H seg
  class AL obs
  class PG,ZS ext
  class R1,F2 destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Entradas do workflow

| Entrada | Quando dispara | O que chega |
|---|---|---|
| Webhook do ticket | O sistema de tickets cria um ticket | Serviço, conteúdo em texto livre, id e código do ticket, data |
| Slack Trigger | Alguém menciona o bot numa thread do canal do fluxo | Texto da mensagem, thread e autor |

---

## Etapa 1 · Entrada do ticket

**Entradas:** o ticket, ou o payload reconstruído no reprocesso.

**O que faz:**

- normaliza o nome do serviço (Unicode NFC, espaços duplicados e caracteres invisíveis) e compara com o serviço de
  LGPD;
- em paralelo, muda o status do ticket para "em atendimento";
- extrai do corpo do ticket o e-mail (ignorando o domínio corporativo), o nome (sem as tags de formatação do sistema
  de tickets), o código e o link do ticket, e converte a data, que chega em inglês;
- carrega a configuração central: canal, URLs, tetos de espera, textos fixos. Nenhum segredo.

**Decisão:** é ou não é um pedido de LGPD.

**Saídas:** contexto do pedido para as etapas seguintes. Ticket que não é de LGPD é descartado em silêncio.

## Etapa 2 · Thread no Slack e hash do e-mail

**Entradas:** contexto do pedido.

**O que faz:**

- se é reprocesso, usa a thread original; se não, abre a thread com a mensagem-raiz (ticket, nome e e-mail, sem CPF);
- registra o pedido na planilha, casando pelo link do ticket. Uma falha na planilha não para o pedido;
- calcula o hash provisório: SHA-256 em hexadecimal de `lower(trim(email))`, num nó criptográfico nativo.

**Decisão:** tem e-mail? Sem e-mail não há hash nem decisão automática.

**Saídas:** thread do pedido e hash provisório. Sem e-mail: alerta e tratamento manual.

## Etapa 3 · Retenção, primeira checagem

**Entradas:** hash provisório.

**O que faz:**

1. valida o formato do hash (64 caracteres hexadecimais);
2. **trava de frescor:** lê quantas linhas a dimensão de retenção tem e quando foi carregada. Vazia ou com mais de
   48 h, para. Sem essa trava, "sem linha" poderia significar "dado velho" e não "sem contrato";
3. lê a decisão do hash: retido ou não, motivo, unidade de negócio, data até quando e quantos contratos sustentam a
   decisão. Sem linha, não há contrato e a pessoa não fica retida.

Tudo com papel só de leitura.

**Regra, em termos gerais:** contratos ativos ou encerrados há menos de cinco anos são retidos por obrigação legal;
algumas categorias de vínculo têm retenção própria.

**Decisão:** retido, não fica, ou erro.

**Saídas:** retido vai para a etapa 4; "não fica" vai para a etapa 5; erro ou dado velho vai para o alerta.

## Etapa 4 · Retido: responde e fecha o ticket

**Entradas:** a decisão de retenção, vinda da etapa 3 ou da recusa da API de contas na etapa 5.

**O que faz:**

- responde o titular no ticket com o motivo e, quando existe, a data até quando os dados ficam guardados;
- diz que os dados são mantidos por obrigação legal ou contratual e que nada foi anonimizado;
- conclui o ticket, registra na planilha e posta o motivo na thread.

**Decisão:** nenhuma; é um ramo terminal.

**Saídas:** ticket concluído. **Nada é alterado em nenhum sistema e nada é registrado no CRM:** o contato não é
bloqueado e o pedido não entra na varredura semanal. Se o titular pedir de novo depois que o prazo vencer, o fluxo
trata como pedido novo.

## Etapa 5 · API de anonimização da plataforma de contas

É a segunda trava antes de qualquer alteração, porque a API tem regra própria de retenção sobre contratos.

**Entradas:** e-mail do pedido.

**O que faz:**

1. busca todos os ids de conta do e-mail no data lake (comparando em minúsculas). No reprocesso, se a busca vier
   vazia, recupera os ids publicados antes na thread, porque a anonimização já trocou o e-mail da conta;
2. sem conta, a etapa "não se aplica" e o fluxo segue;
3. com conta, expande um item por id e chama a API uma vez por conta, capturando a resposta completa mesmo em erro;
4. quando a primeira tentativa não resolve, monta e executa uma retentativa;
5. consolida as tentativas por serviço (conta, identidade, perfil) com o ranking sucesso > aviso = "não encontrado" >
   falha > não tentado. Um "não encontrado" conta como "sem dados a anonimizar"; "não tentado" continua pendente;
6. classifica o resultado lendo primeiro o motivo estruturado da recusa e, como reserva, o texto.

**Decisão:**

| Resultado | Caminho |
|---|---|
| OK, ou OK com aviso não bloqueante | segue para a etapa 6 e leva o aviso para a conclusão |
| Recusa por contrato ativo ou categoria protegida | etapa 4: a regra mais protetora vence |
| Falha técnica | alerta com menção ao time dono; **para antes** do data lake, do registro e da DAG |

**Saídas:** relatório por conta e por serviço na thread.

## Etapa 6 · Data lake legado, só as tabelas permitidas

**Entradas:** e-mail do pedido.

**O que faz:**

- monta uma única consulta com um `SELECT` por tabela permitida, cada um com `LIMIT 1` e devolvendo só o nome da
  tabela. O e-mail vai em minúsculas, com aspas escapadas e `;` e quebras de linha removidos;
- a lista é fechada (cerca de 20 tabelas); um dataset fora dela derruba o nó;
- se achou tabelas, lista na thread; se achou dado de conta, identidade ou perfil e a API de contas não rodou, avisa
  com menção;
- nas famílias de tabelas de leads e pesquisas, gera e executa o `UPDATE` que troca o e-mail por um endereço
  institucional, numa única chamada, e posta o resumo.

**Decisão:** achou tabelas? Tem DML a rodar?

**Saídas:** tabelas encontradas e resumo do DML. Sem tabelas, segue calado.

## Etapa 7 · Registro do pedido no Zé Spot

**Entradas:** e-mail, código do ticket.

**O que faz:**

1. monta o corpo (e-mail, canal e referência do ticket) e o serializa uma vez;
2. assina com HMAC-SHA256 sobre `timestamp.corpo`, usando o segredo guardado na credencial;
3. envia em modo raw, com os headers de timestamp e de assinatura;
4. trata a resposta:

| Resposta | Ação |
|---|---|
| Sucesso | segue |
| Sucesso com contato existente que não pôde ser bloqueado | avisa uma pessoa na thread e segue |
| Timestamp vencido | espera 1 s, reassina e tenta de novo, uma vez |
| 5xx, limite de taxa ou sem resposta | até 3 tentativas, com espera de 15 s e 45 s |
| Outro erro | alerta |

**Saídas:** id do pedido no CRM, hash calculado no banco, contato encontrado, bloqueado e duplicado. Dentro de 24 h,
o mesmo hash devolve o mesmo pedido como duplicado, o que torna o reprocesso seguro.

## Etapa 8 · Retenção, segunda checagem

**Entradas:** hash devolvido pela rota.

**O que faz:**

1. confere o formato do hash da rota e se ele é **igual** ao provisório;
2. repete a trava de frescor;
3. repete a decisão de retenção com o hash da rota.

**Decisão:** liberado para a DAG?

**Saídas:** segue para a etapa 9 só quem continua "não fica". Hash divergente, dado velho ou "retido agora" vão para o
alerta, e a DAG não é disparada. O pedido já está registrado: a varredura semanal da plataforma aplica a regra dela a
ele, e a mensagem de alerta diz isso.

## Etapa 9 · Anonimização na Dataverse (DAG do Airflow)

**Entradas:** id do pedido no CRM.

**O que faz:**

1. pede um token à API do Airflow com o usuário de serviço do n8n;
2. dispara a DAG sob demanda com o id do pedido (nunca o e-mail nem o hash) e um id de execução rastreável. Conflito
   no disparo conta como "a execução já existe";
3. espera 60 s e consulta o status, em laço, até 90 min. Fica na fila se a varredura semanal estiver rodando. Tolera
   até cinco erros HTTP seguidos;
4. lê o resultado publicado pela tarefa de exclusão.

**Por dentro da DAG:** ela lê o hash do pedido no banco do CRM, recusa se a dimensão de retenção estiver vazia ou com
mais de 48 h, refaz a checagem de retenção e só então chama as procedures de anonimização da plataforma para aquele
pedido.

**Decisão:**

| Resultado da DAG | Caminho |
|---|---|
| Anonimizado | etapa 10 |
| "Pedido não encontrado", na primeira vez | espera 60 s (réplica de leitura) e redispara uma vez |
| Retido, falhou ou sem resultado | alerta |

## Etapa 10 · Conferência e fechamento

**Entradas:** id da execução de exclusão.

**O que faz:**

1. valida o id contra uma lista de caracteres permitidos antes de usá-lo no SQL;
2. lê, na tabela de execuções de exclusão, cada objeto tocado: linhas encontradas, linhas alteradas e se houve erro;
3. monta o resumo.

**Decisão:** algum objeto em erro ou zero linhas? Então alerta e o ticket fica aberto.

**Saídas:**

- resumo na thread (pedido no CRM, execução, objetos, linhas, resultado da API de contas, pendências);
- planilha atualizada;
- atividade no ticket com a resposta ao titular: dados pseudonimizados nas bases analíticas, pedido registrado e
  repetido toda semana, dados exigidos por obrigação legal podem ser mantidos, "parcial" quando há pendência;
- ticket concluído.

---

## Alertas: parada segura

Toda parada termina no mesmo trio de nós: monta o motivo, posta na thread com a menção a quem deve agir e marca a
planilha como parada. **Nada é apagado depois de um alerta.** A mensagem sempre termina com a instrução de retomada.

## Reprocesso

1. Alguém menciona o bot na thread com uma palavra de ação (por exemplo, *reprocessar*), como palavra inteira.
2. O fluxo confere que é uma resposta numa thread, que menciona o bot e que tem a palavra de ação.
3. Lê todas as mensagens da thread e reconstrói o contexto do pedido.
4. Posta uma linha avisando que vai rodar de novo e monta um payload sintético que entra na etapa 1.
5. O pedido roda inteiro, na mesma thread. As etapas destrutivas são idempotentes.

## Garantias de ordem (provadas pelo validador)

| Garantia | Como é provada |
|---|---|
| Nada destrutivo antes da primeira trava de frescor e da primeira decisão "não fica" | Cortando essas arestas do grafo, nenhum nó destrutivo fica alcançável |
| Data lake só depois da API de contas aceita ou "não se aplica" | Idem |
| Registro no CRM só depois de retenção, API de contas e data lake | Idem |
| DAG só depois do registro, do hash igual, da segunda trava de frescor e da segunda decisão | Idem |
| Retido, recusa da origem e falha técnica não alcançam nada destrutivo | Busca de alcançabilidade a partir desses nós |
| Nenhum ramo paralelo novo | Contagem de saídas múltiplas fora dos ramos terminais permitidos |
