# 07 · Observabilidade e operação

Retrato de novembro de 2026.

## Três registros por pedido

| Registro | Para quem | O que mostra |
|---|---|---|
| **Thread no Slack** | Time de dados e times donos dos sistemas | O log de auditoria do pedido: abertura, resultado de cada etapa que tem algo a dizer, alertas com menção e a conclusão |
| **Planilha de controle** | Operação | Em que ponto cada pedido está (etapa, status, saída) e onde parou. É o primeiro lugar a olhar quando um caso não fechou |
| **Ticket** | Atendimento e titular | Status oficial e as atividades com a resposta ao titular |

Na versão integrada, a conferência final usa também a **tabela de execuções de exclusão** da plataforma de dados,
objeto a objeto, e o **resultado publicado pela DAG** no Airflow.

## Princípios de comunicação

Definidos na versão unificada e mantidos depois:

1. **Uma thread por pedido.** A primeira mensagem abre a thread; todo o resto responde nela, inclusive as retomadas.
2. **Silêncio quando está tudo bem.** O fluxo não anuncia que vai começar uma etapa. Se está correndo normal, ele só
   fala no resultado e na conclusão.
3. **Ruído reservado para o que importa:** erros, pedidos de ação humana e a conclusão. Assim as menções mantêm o
   valor e ninguém aprende a ignorar o canal.

Exemplo da versão unificada, em número de mensagens por cenário:

| Cenário | Mensagens no canal |
|---|---|
| Ticket que não é de LGPD | 0 |
| Titular retido | 0 (a justificativa vai só ao ticket) |
| Nada encontrado no data lake | 0 (a conclusão vai só ao ticket) |
| Caminho completo, API OK | 4 |
| API falhou e alguém retomou | 6 |
| Erro no warehouse | 4, com o alerta na thread; o ticket não fecha |

Na versão integrada, a thread abre para todo pedido, inclusive o retido, e todo pedido não retido termina com uma
mensagem de conclusão. A mudança foi deliberada: o canal novo é dedicado ao fluxo e cada pedido passa a ter um
registro completo.

## Mensagens da versão integrada

| Momento | Conteúdo |
|---|---|
| Pedido recebido | Raiz da thread: ticket, nome, e-mail (sem CPF) |
| Retido | Motivo e data até quando, "nada foi alterado nem registrado", e que um pedido depois do prazo será tratado como novo |
| API de contas | OK; OK com aviso; relatório de erro com menção ao time dono e "parou antes do BigQuery, do registro e da DAG"; ou retido pela origem |
| Data lake | Tabelas encontradas e resumo do DML |
| Contato não bloqueado no CRM | Aviso com menção; o fluxo segue |
| Divergência na 2ª checagem | Hash ou decisão divergente; DAG não disparada |
| Conclusão | Pedido no CRM, execução de exclusão, objetos e linhas alterados, resultado da API de contas e pendências |
| Qualquer parada | Motivo, menção e a instrução "respondam mencionando o bot com *reprocessar*" |

## Alertas

Toda parada converge para o mesmo ralo de três nós: monta o motivo, posta na thread com menção e marca a planilha como
parada. **Nada destrutivo roda depois de um alerta.** As causas de parada cobertas:

- ticket sem e-mail ou hash inválido;
- dimensão de retenção vazia ou com mais de 48 h (nas duas checagens);
- erro ao ler a retenção;
- falha técnica da API de contas;
- recusa ou erro persistente da rota do CRM;
- hash da rota diferente do hash provisório;
- titular que passou a ser retido na segunda checagem;
- falha ao obter o token ou ao disparar a DAG;
- DAG que não termina em 90 min ou termina com falha, retido ou sem resultado;
- conferência com objeto em erro ou sem nenhuma linha.

Além do ralo do próprio fluxo, a instância do n8n tem um workflow de erro configurado para execuções que quebram fora
dos caminhos tratados.

## Runbook: retomar um pedido parado

1. Ler o alerta na thread: ele diz o motivo e a etapa.
2. Corrigir a causa (por exemplo, esperar o build do dbt para a trava de frescor, ou acionar o time dono da API).
3. Responder **na thread do pedido** mencionando o bot com *reprocessar* (ou outra palavra de ação, como palavra
   inteira).
4. O fluxo reconstrói o pedido a partir da thread e roda do início, na mesma thread. As etapas destrutivas são
   idempotentes: a API de contas trata conta já anonimizada como resolvida, o DML não encontra mais o e-mail, a rota
   do CRM devolve o pedido existente como duplicado dentro de 24 h e a DAG trata conflito de execução como "já
   existe".

## Rotina de operação

| Rotina | Frequência |
|---|---|
| Revisão das primeiras execuções da versão nova (ticket, planilha e execuções de exclusão) | quinzenal nas primeiras semanas, conforme o plano de virada |
| Varredura de anonimização da plataforma de dados, que repete todos os pedidos não retidos | toda semana, após o build do dbt |
| Conferência de que a versão ativa do workflow é igual ao rascunho | a cada sincronização |

## Monitoramento da DAG

O n8n acompanha a execução da DAG por polling: consulta a cada 60 s, até 90 min, e tolera até cinco erros HTTP
seguidos antes de alertar. Se a varredura semanal estiver rodando, a execução sob demanda fica na fila do pool de uma
vaga e o n8n continua esperando. Quando termina, o n8n lê o resultado estruturado (status, motivo, id da execução de
exclusão e contagens) e só então confere a tabela de execuções.

## Manutenção documentada

- **Manual técnico** da versão unificada, gerado a partir do fluxo publicado: visão simples, os desfechos possíveis,
  as etapas com entradas e saídas e as regras de manutenção.
- **Fluxograma e catálogo de mensagens**, gerados executando os próprios nós de mensagem, para que o texto
  documentado seja o texto de produção.
- **Notas no canvas**, uma por etapa, escritas pelo builder.
- Na versão integrada, o processo de ponta a ponta para quem mantém ficou documentado no repositório da plataforma
  de dados.
