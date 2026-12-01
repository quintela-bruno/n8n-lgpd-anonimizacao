# 08 · Qualidade e engenharia

Retrato de novembro de 2026.

Um workflow de LGPD com mais de cem nós não pode ser mantido arrastando caixas no editor. A decisão central de
engenharia foi tratar o workflow como **artefato gerado**: o JSON sai de um builder, passa por um validador que
conhece as regras do negócio, por testes que executam os nós de código e só então é sincronizado com o n8n.

## Workflow como código

| Peça | Linguagem | Papel |
|---|---|---|
| Builder | Python (cerca de 1.900 linhas em cada versão) | Lê o export do fluxo anterior e gera o novo: remove, acrescenta e altera nós, com o motivo de cada mudança num relatório. Determinístico: duas execuções, mesmo arquivo byte a byte |
| Patches | Python | Na versão unificada, cada correção virou um patch idempotente aplicado ao builder (17 no total), o que deixou o histórico de mudanças legível e reaplicável |
| Validador estrutural | Python | Reprova o JSON se uma regra de estrutura, escopo, segurança ou ordem for quebrada |
| Teste do validador por mutações | Python | Gera cópias quebradas de propósito e exige que o validador pegue cada uma |
| Testes simulados | Node.js | Executam os nós de código com stubs do runtime do n8n, na ordem do fluxo |
| Testes com pin data | Python + MCP do n8n | Rodam o workflow de verdade no n8n, com saídas fixas em todo nó externo, e conferem o caminho percorrido |
| Sincronização | Node.js + MCP do n8n | Sobe o JSON por diff de nós, com backup, plano antes de aplicar e releitura |
| Geradores de documentação | Python e Node.js | Produzem o manual técnico, o fluxograma e o catálogo de mensagens a partir do fluxo |

Regra de manutenção: **para mudar o fluxo, muda-se o builder e regenera-se.** O JSON não é editado à mão.

## O que o validador confere

Versão integrada, 45 checagens agrupadas em 15 blocos:

| Bloco | Exemplo de regra |
|---|---|
| Unicidade | Nomes e ids de nó únicos |
| Grafo | Toda conexão aponta para um nó existente; todo nó é alcançável a partir de um gatilho |
| Gatilhos | Só os dois gatilhos esperados, com o path correto e o canal do fluxo; o workflow sai desativado; aviso se o Slack Trigger mudar de webhookId ou se faltar o workflow de erro |
| Referências | Toda referência a outro nó nas expressões aponta para um nó que existe |
| Escopo | Nenhum termo, dataset ou credencial fora do escopo, inclusive nas notas do canvas |
| Respostas ao ticket | Toda resposta termina com o aviso de escopo definido no nó de configuração |
| Snowflake | Só `SELECT`, só nos dois objetos do contrato, só com a credencial de leitura |
| Slack e planilha | Todo envio no canal do fluxo; só a planilha da versão integrada |
| Segredos | Nenhum segredo literal no JSON |
| Credenciais | Ids e nomes exatos das credenciais esperadas; nenhuma sem id |
| Contrato da rota do CRM | Corpo em modo raw, headers de timestamp e assinatura, assinatura HMAC no nó criptográfico |
| BigQuery | Lista fechada de tabelas; DML só nas famílias permitidas |
| **Travas de caminho** | Provas de grafo de que nenhum nó destrutivo é alcançável sem passar pelas travas (abaixo) |
| Sintaxe | Os 37 nós de código passam no parser do Node.js sem serem executados |
| Regressão | Nós removidos de propósito não voltaram |

As **travas de caminho** são a parte mais importante. O validador corta arestas do grafo e prova que o alvo fica
inalcançável:

- nada destrutivo (API de contas, BigQuery, rota do CRM, DAG) sem passar pela primeira trava de frescor e pela
  primeira decisão "não fica";
- registro no CRM só depois da retenção, da API de contas aceita (ou "não se aplica") e do BigQuery;
- lookup e DML só depois da API de contas aceita;
- DAG só depois do registro, do hash da rota igual ao provisório, da segunda trava de frescor e da segunda decisão;
- os ramos de retido, de recusa da origem e de falha técnica não alcançam nada destrutivo;
- nenhum ramo paralelo novo (por causa da ordem de execução v1);
- as condições dos IFs-chave conferem o campo certo.

## Teste do validador por mutações

Um validador que nunca falha não prova nada. O teste de mutações gera **30 cópias quebradas** do workflow, uma regra
por cópia, roda o validador em cada uma e exige que ele falhe com a mensagem esperada; o JSON original tem de passar.
Exemplos de mutação: retido registrando o pedido; registro no CRM sem retenção, sem a API de contas ou sem o
BigQuery; recusa da origem chegando ao BigQuery; DAG sem a segunda retenção ou com hash divergente; credencial com id
errado; tabela fora do escopo; SQL de escrita; canal errado; token literal; corpo JSON em vez de raw na rota; ramo
paralelo.

## Testes simulados dos nós de código

Os nós de código rodam fora do n8n com stubs do runtime (`$json`, `$('nó')`, itens de entrada):

| Versão | Cobertura |
|---|---|
| Unificada | 171 asserções, 0 falha (retomada do pedido, retentativa da API, consolidação por ranking, várias contas por e-mail, recuperação do id pela thread, parse do callback, mensagens) |
| Integrada | 176 checagens, 0 falha, na ordem do fluxo: hash e primeira retenção; cada linha da tabela de respostas da API de contas; BigQuery; corpo e assinatura da rota (conferida como o servidor confere) e todas as respostas; segunda retenção (hash igual, divergente, inválido, frescor, retido agora); DAG, laço, resultado, conferência, alerta e reprocesso |

## Testes com pin data no n8n

Na versão unificada, o workflow rodou **de verdade no n8n** com pin data nos nós externos (warehouse, BigQuery, Slack,
planilha, sistema de tickets e API). Só os nós de lógica executam: sem efeito colateral e sem ativar o fluxo.

| Rodada | Resultado |
|---|---|
| Primeira homologação | 8 de 8 cenários, 77 checagens |
| Após reformular a rota da graduação e o reprocesso | 11 de 11 cenários |

Cenários: sucesso, várias contas, falha da API, sem id de conta, titular retido, callback com sucesso, callback com
erro, retomada por menção, caso com dados no sistema acadêmico, reprocesso limpo e reprocesso reincidente.

**Lições de pin data que viraram regra:**

1. O pin tem de reproduzir o **formato real** do nó. A leitura de uma thread no Slack devolve um item por mensagem,
   não um objeto com a lista.
2. Uma consulta sem resultado devolve **um item vazio**, não zero itens. Com zero itens o n8n não executa os nós
   seguintes, e o teste para num lugar onde a produção não para.
3. O pin precisa ser **coerente com o cenário**. Uma resposta vazia da API desvia para o ramo de falha e mascara o
   caminho que se queria testar.
4. **Stub fiel ao nó real.** Um stub que devolve um campo que o nó real não devolve deixa de testar o caminho real.
   Com o stub fiel, a homologação passou a cobrir de verdade a rota da graduação, e o ajuste dela entrou antes da
   produção.

## Validação contra o n8n

Na versão integrada, a configuração de cada nó foi conferida pela ferramenta de validação do MCP do n8n, só leitura,
e o tipo do nó criptográfico foi checado contra o catálogo de tipos da instância. A conectividade de cada integração
nova foi provada por fluxos temporários antes da virada.

## Processo

- **Especificação antes do código.** Cada versão começou por um plano escrito (decisões, opções avaliadas, riscos,
  fases) e, na versão integrada, por uma análise de riscos dedicada (ver
  [11-analise-de-riscos.md](11-analise-de-riscos.md)).
- **Decisões registradas.** Cada decisão de desenho está comentada no builder e listada na documentação do projeto,
  com data e motivo.
- **Peças em outros repositórios** seguiram o processo de cada um: spec, teste antes do código, branch e worktree
  próprios, checks de CI e fila de merge.
- **Desenvolvimento com IA.** O projeto foi construído com Claude Code como par de programação, com o n8n acessado
  por MCP em modo leitura. Toda mudança em produção passou por OK explícito do Bruno.
- **Somente leitura por padrão.** Investigações no warehouse, no n8n e nos repositórios de outros times foram feitas
  sem alterar nada, e cada documento registra a fonte e a data do retrato.

## Convenções

- Nós com nomes funcionais em português, que dizem o que fazem.
- Um nó de configuração concentra canal, URLs, tetos e textos fixos. Nenhum segredo fica nele.
- Notas do canvas por etapa, escritas pelo builder.
- Credenciais referenciadas por id e nome exatos.
- Datas absolutas em toda a documentação, com o retrato de cada leitura.
