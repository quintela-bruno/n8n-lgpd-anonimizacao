# 03 · Funcionalidades

Catálogo do que o workflow faz, agrupado por função. A ordem exata e as decisões de cada etapa estão em
[10-etapas-do-fluxo.md](10-etapas-do-fluxo.md).

## Entrada e triagem

| Função | O que faz |
|---|---|
| Filtro de serviço | Compara o serviço do ticket com o serviço de LGPD depois de normalizar o texto (Unicode NFC, espaços duplicados, caracteres invisíveis). Qualquer outro serviço é descartado sem ruído |
| Ticket em atendimento | Em paralelo à triagem, muda o status do ticket para "em atendimento" pela API do sistema de tickets |
| Extração do titular | Lê o texto livre do ticket e extrai e-mail, nome, código e link do ticket. O e-mail vem sempre do **corpo** do ticket, nunca do campo de quem abriu, e endereços do domínio corporativo são ignorados: o e-mail do atendente não pode virar alvo |
| Limpeza do nome | Remove tags de formatação que o sistema de tickets injeta no texto (cor, título) |
| Configuração central | Um nó concentra canal, URLs, tetos de espera e textos fixos. Nenhum segredo fica nele |

## Retenção

| Função | O que faz |
|---|---|
| Hash provisório | SHA-256 em hexadecimal de `lower(trim(email))`, calculado por um nó criptográfico nativo do n8n |
| Trava de frescor | Antes de decidir, confere se a dimensão de retenção tem linhas e foi carregada há no máximo 48 h. Se não, para: sem isso, "sem linha" poderia ser um falso "não fica" |
| Decisão por hash | Lê a decisão do hash na visão publicada pela plataforma de dados. Sem linha significa sem contrato, e portanto não fica retido |
| Resposta imediata ao retido | Responde o ticket com o motivo e, quando houver, a data até quando os dados ficam guardados; conclui o ticket. Nada é alterado e nada é registrado |
| Segunda checagem | Repete frescor e decisão com o hash devolvido pelo CRM, logo antes da ação na plataforma de dados |

## Anonimização na origem (plataforma de contas)

| Função | O que faz |
|---|---|
| Descoberta das contas | Busca todos os ids de conta ligados ao e-mail. Se o e-mail tiver mais de uma conta, **todas** são anonimizadas |
| Recuperação no reprocesso | A anonimização troca o e-mail da conta. Num reprocesso, a busca pelo e-mail original não acha mais nada; o fluxo recupera o id publicado antes na thread |
| Chamada por conta | Uma chamada por id, com resposta completa capturada mesmo em erro, e retentativa |
| Consolidação | Junta as tentativas por serviço (conta, identidade, perfil) e escolhe o melhor resultado de cada um por um ranking: sucesso > aviso = "não encontrado" > falha > não tentado |
| Classificação | Decide entre seguir, "retido pela origem" (a API recusou por contrato ou categoria protegida) e "falha técnica" (para e menciona o time dono). O fluxo lê o motivo estruturado da recusa e usa o texto da mensagem só como reserva |
| "Não se aplica" | E-mail sem conta: a etapa é pulada e o fluxo segue |

## Data lake legado (BigQuery)

| Função | O que faz |
|---|---|
| Lookup por existência | Uma única consulta com um `SELECT ... LIMIT 1` por tabela, unidos, que devolve **só o nome das tabelas** onde o e-mail aparece. O fluxo nunca lê o dado pessoal, só a informação de que ele existe |
| Lista fechada | Cerca de 20 tabelas permitidas. Um dataset fora da lista derruba o nó em vez de ser consultado |
| DML automático | Nas famílias de tabelas de leads e pesquisas, troca o e-mail por um endereço institucional. Só roda quando a entrada é e-mail |
| Aviso de cobertura | Se o lookup encontrar dado de conta, identidade ou perfil e a API de contas não tiver rodado, a thread recebe um aviso com menção |

## Registro no CRM (Zé Spot)

| Função | O que faz |
|---|---|
| Montagem do pedido | Corpo com e-mail, canal e referência do ticket, serializado uma única vez |
| Assinatura | HMAC-SHA256 sobre o timestamp e o corpo cru, com segredo guardado na credencial do n8n |
| Envio | Corpo em modo raw, exatamente a string assinada |
| Tratamento de resposta | Relógio vencido: reassina uma vez. Erro 5xx, limite de taxa ou sem resposta: até 3 tentativas com espera crescente. Outros erros: alerta |
| Aviso de contato não bloqueado | Se o contato existe mas não pôde ser bloqueado (por exemplo, por bounce ou reclamação), avisa uma pessoa e segue |

## Anonimização na plataforma de dados (Airflow)

| Função | O que faz |
|---|---|
| Token | Um token novo da API do Airflow por execução |
| Disparo | Dispara a DAG sob demanda com o id do pedido e um id de execução rastreável. Conflito (já existe) conta como "a nossa execução já está lá" |
| Espera | Consulta o status a cada 60 s, até 90 min. A execução fica na fila enquanto a varredura semanal ou outro pedido estão rodando. Tolera até 5 erros HTTP seguidos na consulta |
| Resultado | Lê o resultado publicado pela DAG: anonimizado, retido ou falhou, com o motivo e o id da execução de exclusão. O resultado é aceito como objeto, string JSON ou representação Python |
| Redisparo | "Pedido não encontrado" logo depois do registro pode ser atraso da réplica de leitura do banco do CRM: espera 60 s e redispara uma vez |

## Conferência e fechamento

| Função | O que faz |
|---|---|
| Conferência objeto a objeto | Lê a tabela de execuções de exclusão pelo id da execução. Um objeto marcado como erro, ou zero linhas, gera alerta e o ticket fica aberto. O id só vai ao SQL se passar por uma lista de caracteres permitidos |
| Resumo | Posta na thread o pedido, a execução, os objetos e linhas alterados e as pendências |
| Resposta ao titular | Texto sem jargão: diz que os dados foram pseudonimizados nas bases analíticas, que o pedido fica registrado e a pseudonimização é repetida toda semana, e que dados exigidos por obrigação legal podem ser mantidos. Diz "parcial" quando há pendência e não promete "todos os dados apagados" |
| Fechamento | Atividade no ticket e status "concluído" |

## Funções transversais

| Função | O que faz |
|---|---|
| Thread única por pedido | A mensagem-raiz (ticket, nome, e-mail, sem CPF) abre a thread logo no início. Tudo o mais, inclusive o reprocesso, responde nela |
| Planilha de controle | Uma linha por pedido, casada pelo link do ticket (único), com etapa, status e saída. Falha na planilha não para o pedido |
| Alerta comum | Toda parada termina no mesmo ralo: motivo, menção a quem deve agir, instrução de retomada e planilha marcada como parada |
| Reprocesso pelo Slack | Menção ao bot numa thread com uma palavra de ação (palavra inteira, para "ok" não casar dentro de "token") reconstrói o pedido a partir da thread e roda do início |
| Catálogo de mensagens | Na versão unificada, um script executava os próprios nós de mensagem e gerava o fluxograma e o catálogo de tudo o que o fluxo podia postar, por cenário. Os textos documentados eram exatamente os de produção |
| Manual de manutenção | Na versão unificada, um gerador produzia o manual técnico a partir do fluxo publicado: visão simples, etapas, desfechos e regras de manutenção. Na versão integrada, o processo de ponta a ponta ficou documentado no repositório da plataforma de dados, junto das peças que ela mantém |
