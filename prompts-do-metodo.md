# Prompts do método — "Do prompt à produção"

Prompts genéricos para qualquer projeto (e-SUAS, Escola de Frevo, Novo DOME, Cadastro Gerador, Desapropriação URB...).
Troque o que está entre `{chaves}`. Funcionam em qualquer agente (Claude, Gemini, ChatGPT, Copilot) e IDE.

Ordem de uso:

| # | Prompt | Quando | Gera / atualiza |
|---|--------|--------|-----------------|
| 0 | Convenções | Uma vez, no CLAUDE.md / AGENTS.md do repositório (ou colado no topo de cada prompt, se o agente não lê esses arquivos) | — |
| 1 | Plano de implementação | Início do projeto | **cria** `plano.md`, `decisoes.md`, `pendencias.md`, `tickets.md`, `andamento.md`, `regressao.md` (fluxos críticos), `retomada.md` (a partir do prompt 6) |
| 2 | Divisão de tarefas | Depois do plano aprovado | **cria** `tarefas.md`; acrescenta linhas em `regressao.md` |
| 3 | Questionário do cliente | Junto com as tarefas, e sempre que surgir dúvida de negócio | artefato Questionário |
| 4 | Acompanhamento (painel) | Depois das tarefas; republicado a cada entrega | artefato Acompanhamento |
| 5 | Pendências | Semanal, ou antes de reunião com o cliente | `pendencias.md`, `tickets.md`, cobrança |
| 6 | Retomada (com regressão) | Toda sessão de trabalho (mora no `retomada.md`) | todos os .md |

---

## 0. Convenções (bloco comum)

```text
CONVENÇÕES DO PROJETO {NOME}
A memória do projeto mora no repositório, não na conversa. Arquivos em /docs/projeto/:
- plano.md        arquitetura, fases, ambientes e padrões
- tarefas.md      uma linha por tarefa: id, frente, grupo, camada, dono, título, depende, peso, dias, situação, origem (base | adicionada em AAAA-MM-DD)
- andamento.md    estado atual no topo + registro curto de cada sessão (data, quem, o que foi feito, resultado dos testes, próximo passo)
- decisoes.md     regras de negócio decididas: id Q, pergunta, resposta, quem decidiu, data, fonte (questionário, ofício, e-mail, reunião)
- pendencias.md   o que falta decidir ou receber do cliente/equipe: id, tipo, dono, desde, prazo, trava (ids de tarefas), impacto_dias, regra_padrao
                  tipo: regra | acesso | insumo | decisao-interna | regressao   (infraestrutura NÃO entra aqui: fica em tickets.md)
- tickets.md      pedidos à infraestrutura e merge requests: id (T01...), sistema, status, desde (última movimentação), trava (ids de tarefas), link
- regressao.md    o que precisa continuar funcionando e qual teste garante cada item: id, item, origem (Q/tarefa/bug), teste, crítico, última execução
- retomada.md     o prompt que reabre o projeto

Regras gerais:
- Nunca invente regra de negócio: dúvida vira pergunta no questionário, com contexto, opções e uma sugerida.
- Situações de tarefa: a-fazer | em-andamento | em-revisao | feita | adiantada (seguiu a sugerida, falta confirmação do cliente) | aguardando (pergunta ou ticket).
- Adiantar pela sugerida SÓ se a decisão for de baixo risco e reversível (texto, ordem de tela, filtro, validação de interface).
  Modelagem de banco, cálculo, regra legal/contábil, permissão de acesso, migração ou integração externa: fica "aguardando"; pegue a próxima tarefa desbloqueada.
- Todo commit e merge request cita o id da tarefa: "feat(A7): ..." / "fix(C2): ...". Sem id, a conferência tarefas × commits não funciona.
- Peso = esforço em pontos (1, 2, 3, 5, 8), não percentual. Percentuais são calculados sobre o peso total atual.
- Datas em dias úteis (sem fins de semana e feriados de {CIDADE/UF}).
- Chaves e senhas nunca no prompt nem nos .md: só variável de ambiente (ex.: GITLAB_TOKEN), nunca impressa.
- Todo merge request é revisado por outra pessoa. Produção só por tag criada a partir da main, por uma pessoa.
- Não escreva números que não foram medidos: marque como [estimativa] ou [a confirmar].
```

---

## 1. Plano de implementação

```text
{colar o bloco 0}

Você vai escrever o plano de implementação do projeto {NOME}.

Insumos (leia tudo antes de escrever):
- Pedido/demanda: {texto, ofício, e-mail ou link}
- Sistema atual, se houver: {repositório, URL, banco, prints}
- Documentos de regra de negócio: {links}
- Equipe disponível: {nomes e papéis} | Prazo desejado: {data} | Cliente/área dona: {secretaria, contato}
- Padrões da casa: {stack, pipeline, Keycloak, cofre de segredos, Kubernetes, design system}

Escreva /docs/projeto/plano.md com:
1. Objetivo em 3 linhas e o que está fora do escopo.
2. Situação atual: o que o sistema faz hoje (ou o processo manual) e os problemas.
3. Arquitetura proposta: componentes, stack, integrações, dados, autenticação, ambientes (dev, homologação, produção).
4. Fases e frentes: cada frente = uma branch e um dono, que podem andar em paralelo (ex.: Fundação, Gestão, Portal, Migração).
5. Migração de dados, se houver: origem, volume, regras de de-para, como validar.
6. Infraestrutura a pedir no primeiro dia: banco, cofre de segredos, client no Keycloak, repositório, pipeline, domínio, storage. Cada item vira uma linha em tickets.md.
7. Qualidade: testes por camada, verificações de segurança antes do merge (testes, Semgrep, audit, Trivy), estratégia de regressão (o que é crítico e precisa de teste automatizado desde o início).
8. Riscos e dependências externas, cada um com dono e mitigação.
9. Critérios de aceite da homologação, escritos para o cliente entender.

Em paralelo:
- Toda dúvida de regra de negócio que você encontrar vira uma linha em pendencias.md (tipo: regra) com id Q01, Q02..., contexto, opções e a opção sugerida com justificativa, prazo e regra padrão. NÃO decida por conta própria.
- O que já estiver decidido nos insumos vai para decisoes.md, com a coluna fonte preenchida.
- Cada item de infraestrutura da seção 6 vira uma linha em tickets.md (status: a-pedir).
- Crie regressao.md com os fluxos críticos do sistema (login, cadastro principal, cálculos, relatórios oficiais, integrações), ainda sem teste: eles serão cobertos pelas tarefas.
- Crie retomada.md a partir do modelo de retomada do método, já com o nome do projeto, os repositórios e o comando da suíte de testes.
- Crie andamento.md com o estado "plano em revisão" e o registro desta sessão.

No fim, me mostre: resumo do plano em 10 linhas, a lista de perguntas Q, os tickets de infraestrutura e o que você assumiu sem confirmação.
```

---

## 2. Divisão de tarefas a partir do plano

```text
{colar o bloco 0}

Leia plano.md, decisoes.md e pendencias.md e escreva /docs/projeto/tarefas.md.

Estrutura:
- Plano → Frente (uma branch e um dono) → Grupo (um merge request, revisado por outra pessoa) → Tarefa (uma linha).
- Tabela de tarefas com as colunas:
  id (A1, A2, B1...) | frente | grupo | camada (banco, back, front, infra, migração, teste, doc) | dono | título | depende | peso | dias | situação | origem
- "depende" aponta perguntas (Q07), tickets (T03) ou outras tarefas (A2). Sem dependência: "—".
- "peso" = esforço em pontos (1, 2, 3, 5, 8). Não force soma 100: tarefas novas vão surgir.
- "dias" = estimativa em dias úteis, com granularidade de no máximo 3 dias por tarefa (quebre as maiores).
- "origem" = base para todas as tarefas deste plano. Esta tabela aprovada é a LINHA DE BASE: registre a data de aprovação no topo do arquivo.
- Toda tarefa que cria ou altera comportamento tem, no mesmo grupo, a tarefa de teste correspondente (camada: teste) e uma linha em regressao.md ligando o item ao id da tarefa e da decisão.

Regras:
- Dúvida de negócio vira pergunta no questionário (pendencias.md), com opção sugerida. Nunca deixe a dúvida escondida dentro da tarefa.
- Pergunta sem resposta: marque a tarefa como "aguardando". Adiante pela sugerida e marque "adiantada" só se a decisão for de baixo risco e reversível (ver convenções), anotando o que muda se o cliente escolher outra opção.
- Ordene a fila de cada dono por prioridade; tarefa travada não segura as seguintes.
- Agrupe em pacotes de entrega: tarefas prontas → 1 dia útil congelado para testes de regressão → publicação no dia útil seguinte.

No fim, me mostre: total de tarefas por frente e por dono, caminho crítico, perguntas que travam mais tarefas (ordenadas) e a data provável de cada pacote se todas as respostas chegarem hoje.
```

---

## 3. Questionário do cliente (artefato)

```text
{colar o bloco 0}

Crie o artefato "Questionário — {NOME}": uma página autocontida (HTML + CSS + JS) para o cliente {ÁREA/CONTATO} responder as regras de negócio, sem precisar de Git nem de reunião. Fonte das perguntas: as linhas de tipo "regra" em pendencias.md.

Cada pergunta mostra:
- id (Q07) e título curto
- contexto: o que o sistema faz hoje / por que a dúvida existe, em linguagem do cliente (sem jargão técnico)
- opções em botões de escolha, com uma marcada como "sugerida" e a justificativa
- campo "outra resposta / observação"
- quais entregas ficam aguardando enquanto ela não for respondida, e o prazo
- se houver: a regra padrão que será aplicada se não houver resposta até {data}

Ciclo de vida de cada pergunta:
PENDENTE → ENVIADA (resposta gravada e travada, não muda mais) → REGISTRADA (o agente levou para decisoes.md e destravou a tarefa) → TRÉPLICA (se a resposta ficou ambígua, nova pergunta curta no mesmo fio, exibida como "aguarda sua resposta").

Comportamento:
- O cliente responde em partes; rascunho salvo automaticamente até o envio.
- Filtros: pendentes | aguardam sua resposta (tréplicas) | enviadas | registradas | todas. Contador "x de y respondidas".
- Persistência compartilhada (cliente e equipe veem os mesmos dados): {ESCOLHA UMA: banco do próprio artefato publicado | planilha via Apps Script | endpoint da casa}.
  Cada registro: id da pergunta, opção, texto, nome de quem respondeu, data/hora, estado.
  localStorage só serve para o rascunho; nunca como armazenamento da resposta enviada.
- O estado REGISTRADA e as tréplicas são gravados pelo agente na mesma persistência, para o cliente ver o andamento.
- Se o envio falhar, copie o texto da resposta para o cliente colar num e-mail.
- Agrupe as perguntas por tema e mostre primeiro as que travam mais tarefas.
- Visual: {design system / cores da Prefeitura}; legível no celular.

Regras de redação: uma decisão por pergunta, opções mutuamente exclusivas, nada de pergunta de sim/não sem contexto, nunca peça senha ou dado pessoal.
```

---

## 4. Acompanhamento (painel vivo)

```text
{colar o bloco 0}

Crie (ou atualize) o artefato "{NOME} — Acompanhamento": uma página que mostra o plano vivo a partir dos .md do projeto.
Publicar = ler os .md e EMBUTIR os dados (JSON) no HTML gerado; a página não faz fetch dos .md (via file:// o navegador bloqueia).
Republicar = gerar de novo com os .md atuais e publicar em {artefato | GitLab Pages | servidor interno}. As respostas do questionário podem ser lidas ao vivo da persistência dele.
Abas, sempre nesta ordem:
Cronograma | Plano | Tarefas | Questionário | Pendências | Tickets | Regressão | Retomar

Cronograma (calculado, não chutado):
- Duração em dias úteis, sem fins de semana e feriados.
- Início de cada tarefa = o mais tarde entre o dia útil seguinte à resposta de que depende e o dia em que o dono fica livre.
- Uma fila por desenvolvedor, por prioridade; tarefa travada não segura as seguintes.
- Pacotes de entrega: 1 dia útil congelado para testes de regressão e publicação no dia útil seguinte.
- Tarefa aguardando resposta aparece hachurada, com a data que teria se a resposta chegasse hoje.
- Cálculo (percentuais sobre o peso total ATUAL, que inclui tarefas adicionadas):
  previsto (%) = Σ (peso × fração da janela da LINHA DE BASE já decorrida) ÷ peso total × 100
  feito (%)    = Σ peso das tarefas feitas e adiantadas ÷ peso total × 100 (adiantadas contam, com marca "a confirmar")
  Tarefa aguardando continua no previsto pela data da linha de base: o atraso existe e precisa aparecer.
- Separe a diferença em duas partes: atraso da equipe × atraso aguardando cliente/infra (peso previsto de tarefas aguardando pergunta ou ticket).
- Selo da frente e do projeto: feito − previsto ≥ 2 → adiantado; > −2 → em dia; > −8 → atenção; senão → atrasado.
- Mostre o escopo adicionado (tarefas com origem "adicionada"): quantidade e peso.
- Recalcule a cada resposta nova do questionário.

Outras abas:
- Plano: resumo de plano.md.
- Tarefas: tabela filtrável por frente, dono e situação. Duas marcas independentes:
  situação (selo): a-fazer | em-andamento | em-revisao | feita | adiantada | aguardando
  dependência (cor): amarelo = pergunta sem resposta; laranja = ticket aberto; azul = adiantada pela sugerida; verde = decidida pelo cliente; sem cor = sem dependência.
- Questionário: link e contagem por estado; quais perguntas travam quais tarefas.
- Pendências: pendencias.md, ordenado por impacto_dias; inclui as pendências automáticas de regressão.
- Tickets: tickets.md, com dias úteis parado e tarefas que trava.
- Regressão: itens de regressao.md com o resultado da última execução (passou/falhou/sem teste) e a data. Item crítico com "sem teste" ou "falhou" vira pendência automática (tipo: regressao) e aparece em vermelho.
- Retomar: o conteúdo de retomada.md, com botão de copiar.

Topo da página: selo geral, previsto × feito em barra (barra = feito, traço = previsto para hoje), próxima entrega, nº de perguntas abertas, nº de tickets abertos, data da última atualização.
Uma frase fixa para o cliente: "O cronograma é uma responsabilidade compartilhada: a equipe implementa, o cliente responde."
Não invente dados: se um .md não tiver a informação, mostre "sem dado".
```

---

## 5. Pendências

```text
{colar o bloco 0}

Faça a revisão de pendências do projeto {NOME}. Leia pendencias.md, tickets.md, tarefas.md, decisoes.md e as respostas novas do questionário.

1. Atualize pendencias.md:
   - Registre respostas novas (vão para decisoes.md; a pendência sai da lista e a tarefa destrava).
   - Para cada pendência aberta: id, tipo (regra | acesso | insumo | decisao-interna | regressao), dono, desde quando (dias úteis), tarefas que trava, impacto em dias no cronograma, prazo e regra padrão se não houver resposta.
   - Resposta ambígua: abra tréplica (pergunta curta no mesmo fio).
   - Para cada item crítico de regressao.md "sem teste" ou "falhou", garanta uma pendência tipo regressao (dono: dev da frente).
2. Atualize tickets.md: status, desde (última movimentação) e tarefas que trava, para cada pedido à infraestrutura e cada merge request (consulte {Redmine/GitLab} se tiver acesso; senão marque "verificar"). Infraestrutura fica só aqui, não em pendencias.md.
3. Ordene por impacto (dias de atraso causados × nº de tarefas travadas).
4. Gere três saídas curtas:
   a) Mensagem ao cliente, cordial e objetiva: o que falta responder, link do questionário, o que cada resposta destrava e a data que a entrega ganha se responder até {data}.
   b) Cobrança à infraestrutura: tickets parados há mais de {N} dias úteis, com número e o que trava.
   c) Resumo interno em 5 linhas para a gestão: selo, maiores bloqueios, decisões tomadas desde a última revisão.
5. Registre a revisão em andamento.md e republique o painel.
```

---

## 6. Retomada (com testes de regressão)

> Mora no `retomada.md` do repositório e vira comando (ex.: `/retomar`). Qualquer analista ou agente continua de onde parou.

```text
{colar o bloco 0 SÓ se ele não estiver no CLAUDE.md / AGENTS.md do repositório}

Retome o projeto {NOME} de onde parou.

LER
1. git pull em {repositórios}. Leia andamento.md (primeiro), tarefas.md, pendencias.md, decisoes.md, tickets.md e regressao.md. Consulte plano.md quando a tarefa tocar arquitetura, escopo ou critério de aceite.
2. Leia as respostas novas do questionário; registre em decisoes.md e destrave as tarefas. Se uma resposta muda algo já feito ou adiantado pela sugerida, crie a tarefa de ajuste e marque os itens de regressao.md afetados.

CONFERIR
3. Siga as regras do projeto (abaixo) e confira tickets, merge requests e pipelines.
4. Compare tarefas × commits pelo id no commit/MR (feat(A7): ...) e aponte divergências (tarefa "feita" sem commit, commit sem id ou sem tarefa).
5. Diga se cada frente está adiantada, em dia, em atenção ou atrasada (feito − previsto), separando atraso da equipe e atraso aguardando cliente/infra.
6. LINHA DE BASE DE REGRESSÃO: antes de mexer em qualquer coisa, rode a suíte rápida ({comando, ex.: npm test}: unitários e integração). Registre o resultado em andamento.md. Se algo já estiver falhando, isso é a primeira tarefa da sessão: não comece trabalho novo em cima de base quebrada.
   A suíte E2E ({ex.: npm run test:e2e}) é obrigatória quando a tarefa toca um fluxo crítico de regressao.md, antes de todo MR (passo 9) e no congelamento do pacote (passo 10).

TRABALHAR
7. Pegue a próxima tarefa da fila do dono {nome}. Dúvida de negócio vira pergunta no questionário. Sem resposta: adiante pela sugerida e marque "adiantada" SÓ se for de baixo risco e reversível; caso contrário, mantenha "aguardando" e pegue a próxima tarefa desbloqueada.
   Tarefa nova criada nesta sessão (ajuste de regra, teste de bug) entra em tarefas.md com origem "adicionada em {data}".
8. Regressão durante o trabalho:
   - Bug corrigido: primeiro escreva o teste que reproduz o bug (falha), depois corrija (passa). Esse teste entra na suíte para sempre e ganha uma linha em regressao.md.
   - Funcionalidade nova ou regra nova: teste automatizado no mesmo merge request, citando o id da tarefa e da decisão (ex.: "A7 / Q12").
   - Análise de impacto: liste os módulos que a mudança toca e os itens de regressao.md ligados a eles; rode esses testes primeiro e depois a suíte inteira.
   - Nunca apague, pule (skip) ou afrouxe um teste para fazer o pipeline passar. Se o comportamento esperado mudou por decisão do cliente, atualize o teste citando a decisão em decisoes.md.
9. Antes de abrir o merge request: suíte rápida + E2E + Semgrep, audit e Trivy localmente, tudo verde. Título do MR com o id do grupo/tarefa; cole o resumo dos testes no MR.

ENCERRAR (a cada entrega)
10. Pacote de entrega: congele por 1 dia útil para o roteiro de regressão de homologação (testes automatizados + checklist manual dos fluxos críticos de regressao.md); publique no dia útil seguinte, por tag criada a partir da main, por uma pessoa.
11. Atualize os .md (tarefas, andamento, decisões, pendências, tickets, regressao.md com data e resultado da última execução; item crítico sem teste ou falhando vira pendência tipo regressao) e republique o painel.
12. Escreva em andamento.md: o que foi feito, testes adicionados, resultado da suíte, próximo passo.

REGRAS DO PROJETO (cada erro que o agente já cometeu vira uma linha aqui e não se repete)
- {ex.: o pipeline recusa imagem sem tag de versão}
- {ex.: migrations sempre reversíveis}
- Chaves só em variável de ambiente, nunca impressas.
```

### O que é o `regressao.md` (resposta à pergunta sobre testes de regressão)

Teste de regressão = reexecutar os testes depois de cada mudança para garantir que **o que já funcionava continua funcionando**. No método, isso deixa de depender da memória de alguém e vira um artefato versionado, lido em toda retomada:

```markdown
# regressao.md — {NOME}
Suíte rápida: `npm test`   |   E2E: `npm run test:e2e`   |   Última execução: 2026-12-06 · 142 passaram · 0 falharam

| id  | O que precisa continuar funcionando           | Origem        | Teste automatizado              | Crítico | Última execução |
|-----|-----------------------------------------------|---------------|---------------------------------|---------|-----------------|
| R01 | CPF aceita só 000.000.000-00 e valida dígito  | Q04 / A3      | tests/cpf.spec.ts               | sim     | passou 06/12    |
| R02 | Matrícula bloqueia aluno com idade fora da faixa | Q12 / B5   | tests/matricula.spec.ts         | sim     | passou 06/12    |
| R03 | Bug #31: relatório duplicava famílias         | bug / C2      | tests/relatorio-dup.spec.ts     | sim     | passou 06/12    |
| R04 | Login pelo Keycloak e logout                  | plano         | e2e/login.spec.ts               | sim     | passou 06/12    |
| R05 | Exportação em PDF com brasão                   | Q20 / D1      | — (checklist manual)            | não     | conferido 05/12 |
```

Como ele responde ao "e os testes de regressão?":

1. **Toda regra decidida pelo cliente vira teste.** O questionário alimenta o `decisoes.md`, que alimenta o `regressao.md`: a regra de negócio chega antes do código e fica protegida depois dele.
2. **Todo bug corrigido ganha um teste que o reproduz**, para não voltar.
3. **A retomada roda a suíte antes e depois do trabalho**: suíte rápida no começo (linha de base), E2E quando tocar fluxo crítico, tudo antes do MR. O agente não começa em base quebrada nem entrega quebrando o que existia.
4. **Análise de impacto**: quando o cliente muda uma resposta, o agente sabe quais testes e itens são afetados.
5. **Pipeline e governança**: suíte + Semgrep/audit/Trivy antes do merge; revisão humana; 1 dia útil congelado por pacote para a regressão de homologação; produção só por tag.
6. **Visível no painel**: aba Regressão com passou/falhou/sem teste. Item crítico "sem teste" aparece como pendência.
