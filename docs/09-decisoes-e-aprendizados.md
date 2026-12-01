# 09 · Decisões e aprendizados

Retrato de novembro de 2026.

## Decisões de arquitetura (ADRs resumidos)

### ADR-01 · Um workflow com vários gatilhos (julho de 2026)

- **Contexto:** três fluxos assíncronos, ligados por callback, menção no Slack e planilha.
- **Opções:** (A) manter os três e inserir a nova etapa no primeiro; (B) um workflow único com vários gatilhos;
  (C) um quarto fluxo só para a nova etapa, chamado pelos outros.
- **Decisão:** B. O n8n aceita vários gatilhos no mesmo workflow, e cada um inicia uma execução independente. O
  comportamento assíncrono continua; muda só a organização. Com a nova etapa automática, o fluxo de confirmação
  manual perdia a razão de existir.
- **Trade-off:** canvas grande e uma virada que exige cuidado com os paths de webhook, que não podem estar ativos em
  dois fluxos ao mesmo tempo. Mitigação: mesmos paths, janela de troca e os fluxos antigos guardados para rollback.

### ADR-02 · Todas as contas do e-mail são anonimizadas (julho de 2026)

Um e-mail pode ter mais de uma conta. O fluxo anonimiza todas, uma chamada por conta, e só segue para o warehouse se
**todas** derem certo. Se a API devolver menos respostas que contas chamadas, isso vira erro explícito, em vez de
seguir ignorando a conta que faltou.

### ADR-03 · A thread vira log de auditoria (julho de 2026)

Antes, a thread era o ponto de ação: alguém confirmava e mencionava o bot para o processo andar. Depois, o bot narra
o resultado de cada etapa e só pede ação quando um caso precisa de alguém. Junto vieram os princípios "uma thread por pedido" e
"silêncio quando está tudo bem".

### ADR-04 · Retomar é reprocessar do início (julho de 2026)

Quando alguém retoma um caso parado, o fluxo não continua do ponto da parada: reprocessa o pedido inteiro. Um caso
pode esperar dias por outro time, e nesse tempo uma carga pode ter trazido o dado de volta. Reprocessar refaz a
descoberta e anonimiza o que voltou; o que já foi feito não se repete, porque as etapas destrutivas são idempotentes.

### ADR-05 · Fazer tudo o que é automatizável antes de esperar pessoas (julho de 2026)

Na versão original, um caso com dados no sistema acadêmico da graduação era encaminhado por alerta ao time
responsável. Na versão unificada, o fluxo fazia antes todo o automatizável (data lake e API de contas) e só então
esperava o time responsável para concluir.

### ADR-06 · De executor a orquestrador (novembro de 2026)

- **Contexto:** a nova plataforma de dados tem um escritor por banco, a retenção num lugar só e nenhuma tarefa
  agendada fora do Airflow. Ela já tinha procedures de anonimização e uma varredura semanal.
- **Decisão:** o n8n não escreve no warehouse e não cria procedure nova. Ele lê a retenção e pede a anonimização à
  plataforma.
- **Porquê:** um `UPDATE` do n8n numa tabela analítica seria desfeito no build seguinte, não alcançaria a camada bruta
  e quebraria as regras de arquitetura da plataforma.

### ADR-07 · Uma DAG nova, manual e de finalidade única (novembro de 2026)

- **Opções:** disparar a DAG diária de manutenção com um parâmetro, ou criar uma DAG sob demanda.
- **Decisão:** DAG nova, sem agenda, disparada pelo n8n, com o código da varredura movido para um módulo comum usado
  pelas duas.
- **Porquê:** a DAG diária roda outras tarefas junto, aceita uma execução por vez (o pedido ficaria na fila atrás da
  agendada) e processa todos os pedidos. A DAG nova anonimiza só aquele pedido, sem recarregar o CRM nem rodar o dbt.
  As duas dividem um pool de uma vaga, para nunca rodarem ao mesmo tempo.

### ADR-08 · A porta de entrada do pedido é uma rota autenticada do CRM (novembro de 2026)

- **Opções:** (A) registrar o pedido no Zé Spot; (B) a plataforma ler os tickets de LGPD da sua cópia do sistema de
  tickets; (C) o n8n escrever direto na plataforma.
- **Decisão:** A, por uma rota nova, autenticada por HMAC, idempotente e que não cria contato.
- **Porquê:** é o desenho previsto pela plataforma, coloca o pedido na fila permanente da varredura semanal e bloqueia
  a comunicação com o titular no CRM na mesma chamada. C quebraria as regras de escrita. A rota foi construída neste projeto, por PR no
  repositório do CRM, em vez de só pedida ao time dono.

### ADR-09 · Duas checagens de retenção e o hash oficial do banco (novembro de 2026)

O n8n decide a primeira vez com um hash provisório, calculado por ele. A rota do CRM devolve o hash calculado no
banco, que é o que a DAG vai usar. Antes de disparar a DAG, o fluxo exige hash igual e refaz o frescor e a decisão.
Isso cobre a divergência de normalização e a mudança de decisão entre a primeira checagem e a ação.

### ADR-10 · A DAG recebe o id do pedido, não o hash (novembro de 2026)

Com o hash como parâmetro, quem tivesse a credencial do Airflow escolheria quem anonimizar. Com o id de um pedido
formal, a DAG lê o hash no banco do CRM, refaz a retenção por dentro e só age sobre pedido registrado. Efeito
colateral bom: o hash não fica nos parâmetros nem na tela do Airflow.

### ADR-11 · A ordem das etapas (novembro de 2026)

Retenção → API de contas → data lake → registro no CRM → retenção de novo → DAG. A API de contas tem trava própria de
retenção e pode recusar casos que a regra da plataforma libera; rodando antes, ela funciona como segunda trava e, se
recusar, nada mais foi tocado. O registro fica por último antes da DAG porque bloqueia o CRM e põe o pedido na fila
permanente.

### ADR-12 · Isolar o escopo pelo sistema (novembro de 2026)

O fluxo cobre as unidades de negócio que estão na nova plataforma e só toca em sistemas que pertencem a elas. Ele não
precisa saber se o titular também tem vínculo com outra unidade, porque nada do que é dela é lido ou alterado. Um
validador garante isso no JSON.

### ADR-13 · Automático de ponta a ponta

A versão integrada não tem portão de aprovação humana antes das etapas destrutivas. As travas estão no fluxo, na
DAG, na API de contas e no validador, e uma pessoa entra quando algo para. A aprovação por execução foi avaliada na
análise de riscos e ficou como opção.

## Problemas de engenharia resolvidos

| Problema | Mecanismo envolvido | Solução |
|---|---|---|
| Procedure com direitos do dono no Snowflake | A procedure de exclusão do warehouse legado roda com os direitos do dono, e recriar com substituição redefine dono e permissões. Sem permissão de uso, o Snowflake responde "função desconhecida" em vez de "sem permissão" | Posse alinhada ao papel original, com as permissões copiadas, e o padrão de recriar sempre copiando permissões. Validado no primeiro teste real da migração |
| Rascunho e versão publicada no n8n | O n8n guarda rascunho e versão publicada; a atualização pelo MCP muda só o rascunho | Publicar e conferir que a versão ativa é igual ao rascunho em toda sincronização |
| Reprocesso depois da troca do e-mail da conta | A API troca o e-mail da conta, então a busca pelo e-mail original não encontra mais a conta | Recuperar o id da conta, que não muda, a partir da thread |
| Leitura completa da thread | O nó do Slack devolve um item por mensagem | Juntar todos os itens antes de reconstruir o pedido |
| Palavra de ação no Slack | Casar por trecho de texto encontra "ok" dentro de "token" e "look" | Exigir palavra inteira |
| Consolidação das respostas de serviços externos | "Não encontrado" e sucesso pedem pesos diferentes, e os avisos de cada tentativa precisam ser preservados | Ranking por desfecho e avisos coletados das duas tentativas cruas |
| Roteamento para a API de perfil | Decidir por trecho de nome de tabela é frágil | Regra refeita; o fluxo passou a preferir campos estruturados (ver lição 3) |
| Codificação dos exports | O download dos fluxos precisa de UTF-8 explícito para preservar acentos | Download com UTF-8 forçado antes do build |
| Assinatura HMAC sobre o corpo | O nó HTTP em modo JSON reserializa o corpo | Corpo em modo raw, a mesma string assinada; validador confere |
| Estado por pedido na planilha | A mesma pessoa pode abrir mais de um pedido | Casar pelo link do ticket |
| Ordem das escritas de estado | A ordem de execução v1 termina um ramo antes do outro | Escritas em linha e validador contra ramos paralelos novos |

## Lições

1. **Leia o que roda.** O primeiro passo da retomada foi ler os fluxos publicados, em modo leitura, e documentar o
   que de fato executava: a fonte de verdade é o que está em produção.
2. **Em processo de baixo volume, cada caminho roda poucas vezes.** Teste real cedo e alerta explícito em toda parada
   valem mais que cobertura teórica.
3. **Decidir por identificador estável, não por texto.** Sempre que possível, o fluxo decide pelo código estável da
   resposta ou por um campo estruturado, e usa o texto só como reserva. Assim ele continua estável quando outro
   sistema muda uma mensagem ou um nome de tabela.
4. **Teste o validador.** O teste por mutações é o que prova que as travas de caminho realmente reprovam um fluxo
   errado.
5. **Pin data fiel.** Stub mais generoso que a realidade deixa de testar o caminho que importa.
6. **Quem apaga é o dono do sistema.** O orquestrador coordena e confere; cada sistema anonimiza pela sua porta.
7. **Papel administrativo não é acesso universal.** No Snowflake, o papel de administração de conta não herda
   automaticamente privilégio de leitura em tabelas; papéis de serviço recebem permissões explícitas.

## Próximos passos

- Modo sombra por replay: decidir, sem agir, sobre pedidos já atendidos e comparar com a decisão registrada.
- Comparação completa da regra de retenção nova contra a anterior em todos os e-mails, além da amostra.
- Checagem por várias chaves: além do hash do e-mail, os ids de conta encontrados.
- Checagem adicional da identidade do titular do pedido.
- Trocar a visão de retenção por uma função que responda um hash por vez, reduzindo o que o papel do n8n enxerga.
- Aviso da plataforma ao n8n no fim da DAG, no lugar do polling.
- Medir o custo de cada execução sob demanda e agrupar pedidos se o volume crescer.
