# 06 · Segurança e privacidade

Retrato de novembro de 2026. Este é um sistema de privacidade: cada decisão de segurança aqui protege o titular de
duas formas opostas. Ninguém pode ser anonimizado sem direito, e ninguém que pediu pode ficar com o dado exposto mais
do que o necessário.

## Privacy by design

| Prática | Como foi aplicada |
|---|---|
| **E-mail só em hash no warehouse** | O SQL que vai ao Snowflake recebe só o SHA-256 de `lower(trim(email))`. O e-mail em claro não aparece no histórico de consultas |
| **Pedido registrado só com o hash** | A rota do CRM grava o pedido com o hash calculado no banco e não registra o e-mail em log |
| **Descobrir onde o dado está sem lê-lo** | O lookup no data lake devolve só o nome das tabelas em que o e-mail aparece (`LIMIT 1` por tabela). Nenhuma linha de dado pessoal sai do BigQuery |
| **CPF fora dos canais de operação** | A versão integrada não publica CPF no Slack e não faz busca por CPF. Ticket sem e-mail vai para tratamento manual |
| **Mínimo no Slack** | A mensagem-raiz da thread tem ticket, nome e e-mail; o resto são resultados e alertas. O dado completo fica no ticket |
| **Alvo vem do corpo do pedido** | O e-mail é extraído do texto do ticket, não do campo de quem abriu, e endereços do domínio corporativo são ignorados. O e-mail do atendente nunca vira alvo |
| **Resposta honesta ao titular** | O texto diz "pseudonimizados nas bases analíticas", que o pedido é repetido toda semana e que dados exigidos por obrigação legal podem ser mantidos. Diz "parcial" quando há pendência. Sem jargão técnico e sem nome de sistema interno |

## Travas contra anonimização indevida

A regra de ouro do projeto é **na dúvida, retém e chama uma pessoa**. Ela virou travas concretas, cada uma num lugar:

| Trava | Onde vive | O que impede |
|---|---|---|
| Frescor do dado de decisão | n8n (duas vezes) e DAG | Decidir com dimensão vazia ou com mais de 48 h, quando "sem linha" poderia ser um falso "não fica" |
| Retenção antes de qualquer ação | n8n | Qualquer chamada destrutiva sem uma decisão "não fica" válida |
| Retenção da origem | API da plataforma de contas | Anonimizar conta com contrato ativo ou categoria protegida. Se ela recusa, o fluxo para tudo: a regra mais protetora das duas vence |
| Hash oficial conferido | n8n | Disparar a DAG com um hash diferente do que o banco calculou |
| Segunda checagem de retenção | n8n | Agir sobre alguém que passou a ser retido entre a primeira checagem e a ação (por exemplo, uma compra nova) |
| DAG por id de pedido | DAG | Anonimizar uma pessoa arbitrária com uma credencial comprometida ou um erro de lógica: a DAG só aceita o id de um pedido formal, lê o hash no banco e refaz a retenção por dentro |
| Lista fechada no data lake | n8n e validador | Consultar ou alterar uma tabela fora do escopo. Dataset fora da lista derruba o nó |
| DML só por e-mail | n8n | `UPDATE` automático a partir de um identificador mais fraco |

## Autenticação, autorização e segredos

| Credencial | Tipo | Escopo |
|---|---|---|
| Snowflake | Usuário de serviço com papel **só de leitura**, dedicado ao n8n e declarado por DDL versionado | Lê a visão de retenção e a tabela de execuções de exclusão, num warehouse de BI |
| Airflow | Usuário de serviço com papel de aplicação restrito | Dispara e lê uma única DAG. Senha no Vault, entregue ao cluster por ExternalSecret |
| Rota do CRM | Segredo HMAC exclusivo da rota | Segredo no AWS Secrets Manager e no cofre de credenciais do n8n; nunca no JSON do fluxo |
| API de contas | Header Auth no cofre do n8n | Referenciada por credencial; nunca no JSON do fluxo |
| Slack, planilha, BigQuery, sistema de tickets | Credenciais nativas do n8n | Referenciadas por id e nome; o validador exige os ids exatos |

Outros cuidados:

- **Nenhum segredo literal no JSON.** O validador procura padrões de token e reprova; um dos testes de mutação injeta
  um token inventado para provar que ele pega.
- **Assinatura com janela de tempo.** A rota aceita só requisições assinadas sobre o corpo cru, com timestamp dentro de uma
  janela curta, e recusa qualquer chave não prevista no corpo.
- **Token do Airflow por execução**, de vida curta, sem ser copiado para o contexto do fluxo.
- **SQL montado com cuidado.** Os valores que vão ao SQL são hashes com formato validado ou ids que passam por uma
  lista de caracteres permitidos. Nas tabelas do data lake, aspas são escapadas e `;` e quebras de linha são
  removidos antes de montar a consulta.

## Isolamento de escopo

O fluxo cobre as unidades de negócio que estão na nova plataforma de dados. O que é exclusivo da graduação segue com
o processo do time responsável. O isolamento é feito **pelo sistema**, não pela pessoa: o fluxo só toca em sistemas
que pertencem às unidades cobertas e não precisa saber se o titular também tem vínculo com outra.

O validador reprova o workflow se encontrar:

- a credencial do warehouse legado;
- qualquer dataset ou termo da graduação, inclusive nas notas do canvas;
- um nó Snowflake com SQL de escrita ou fora dos dois objetos do contrato;
- envio ao Slack fora do canal do fluxo;
- uma planilha diferente da planilha da versão integrada.

## Ameaças consideradas

| Ameaça | Tratamento |
|---|---|
| Pedido forjado de exclusão | O pedido entra por uma rota própria, autenticada por HMAC e com janela de tempo. Ela também não cria contato novo para um e-mail desconhecido |
| Credencial do orquestrador comprometida | A DAG não aceita hash nem e-mail como parâmetro; só id de pedido formal, com retenção refeita por dentro. O papel do Airflow alcança uma única DAG |
| Escrita indevida no warehouse | O n8n tem papel só de leitura; a escrita é exclusiva dos papéis da própria plataforma |
| Vazamento de PII por logs e mensagens | E-mail em hash no warehouse, rota sem log de e-mail, CPF fora do Slack |
| Disparo acidental de reprocesso | A palavra de ação precisa ser palavra inteira, para que "ok" não case dentro de palavras como "token" ou "look" |
| Erro humano no deploy | Sync que recusa fluxo ativo, backup antes de cada envio, plano antes de aplicar e conferência da versão publicada |

## Postura de trabalho

- Os workflows publicados só foram lidos pelo MCP do n8n, em modo leitura, até haver ordem explícita para mudar.
- Toda alteração passou primeiro por um JSON local, validação e testes. A sincronização para o n8n, a publicação e a
  ativação só aconteceram com OK explícito.
- Testes em produção usaram pin data ou fluxos temporários sem efeito colateral, arquivados depois.
