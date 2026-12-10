# O agente esquece. O projeto, não.

**Do prompt à produção: artefatos de IA para otimizar e monitorar planos de implementação.**

Este repositório reúne a videoaula e os prompts de um método para levar um plano de implementação do prompt à produção com agentes de IA. O método usa só arquivos de texto versionados no Git e páginas simples, que deixam o andamento visível para a equipe e para o cliente.

Funciona com qualquer agente (Claude, Gemini, ChatGPT, Copilot) e em qualquer IDE. Não depende de fornecedor: qualquer agente gera os arquivos e qualquer agente os lê.

## Conteúdo

| Arquivo | O que é |
|---|---|
| [`Apresentação Dev-Fest 2026 - Do prompt à produção.mp4`](Apresenta%C3%A7%C3%A3o%20Dev-Fest%202026%20-%20Do%20prompt%20%C3%A0%20produ%C3%A7%C3%A3o.mp4) | A videoaula completa (cerca de 17 min, legendada) |
| [`prompts-do-metodo.md`](prompts-do-metodo.md) | Os prompts do método, prontos para adaptar a qualquer projeto |

## O problema

Quem trabalha com agente conhece estas três dores:

1. **O agente esquece.** Fechou a sessão, foram junto as regras, as decisões e o que já deu errado.
2. **A regra mora no cliente.** Dúvida de negócio vira reunião, e-mail perdido e código no chute.
3. **O projeto depende de quem estava lá.** No serviço público, projeto troca de mãos o tempo todo.

O agente escreve código rápido. O que trava é **contexto**, não código.

## O método em cinco peças

1. **Questionário.** Cada dúvida de negócio vira uma pergunta com opções e uma sugerida. O cliente responde numa página, sem Git e sem reunião, e assume o papel de PO de forma assíncrona.
2. **Memória.** Plano, tarefas, decisões, pendências e tickets ficam em arquivos `.md`, versionados no Git junto com o código.
3. **Agente na IDE.** O agente lê a memória, codifica, testa e abre o merge request. É a única peça que muda de ferramenta para ferramenta.
4. **Painel vivo.** Uma página gerada a partir dos arquivos mostra o previsto contra o feito, as pendências e os tickets.
5. **Retomada.** Um prompt reabre o projeto de onde parou, para qualquer pessoa ou agente.

O ponto central: **nada importante fica só no chat.**

### Os arquivos da memória

Ficam em `/docs/projeto/` e são texto simples: entram no Git, aparecem no diff e qualquer agente lê.

| Arquivo | Conteúdo |
|---|---|
| `plano.md` | Arquitetura, fases, ambientes e padrões |
| `tarefas.md` | Uma linha por tarefa, com situação, dono, dependências e peso |
| `andamento.md` | Estado atual e um registro curto de cada sessão. É o primeiro arquivo que quem retoma lê |
| `decisoes.md` | Regras de negócio decididas, com quem decidiu e a fonte |
| `pendencias.md` | O que falta decidir ou receber, e quais tarefas isso trava |
| `tickets.md` | Pedidos à infraestrutura e merge requests |
| `regressao.md` | O que precisa continuar funcionando e qual teste garante cada item |
| `retomada.md` | O prompt que reabre tudo, usado como comando (ex.: `/retomar`) |

## Os prompts

O arquivo [`prompts-do-metodo.md`](prompts-do-metodo.md) traz sete prompts genéricos. Troque o que está entre `{chaves}` pelos dados do seu projeto.

| # | Prompt | Quando usar |
|---|---|---|
| 0 | Convenções | Uma vez, no `CLAUDE.md` / `AGENTS.md` do repositório |
| 1 | Plano de implementação | No início do projeto |
| 2 | Divisão de tarefas | Depois que o plano for aprovado |
| 3 | Questionário do cliente | Junto com as tarefas, e sempre que surgir dúvida de negócio |
| 4 | Acompanhamento (painel) | Depois das tarefas, republicado a cada entrega |
| 5 | Pendências | Toda semana, ou antes de reunião com o cliente |
| 6 | Retomada (com regressão) | Em toda sessão de trabalho |

## Como começar

Cabe numa tarde e não depende de ferramenta:

1. Crie o arquivo de andamento.
2. Escreva a retomada.
3. Pergunte ao cliente com opções, e uma sugerida.
4. Publique um painel que lê os arquivos.
5. Feche o ciclo: cada entrega termina atualizando a memória.

## Resultados na Prefeitura do Recife

Os números abaixo saem dos painéis dos projetos.

- **Novo DOME (Diário Oficial do Recife):** 7 dias do repositório criado à produção, 33 dias antes do previsto. Reescrita completa de PHP com Apache Solr para Java, Spring Boot, React e PostgreSQL no Kubernetes. Duas pessoas, 94 de 97 tarefas concluídas, 134 merge requests, 42 regras de negócio fechadas pelo questionário (36 respondidas em um dia) e cerca de 4 mil edições migradas.
- **Escola de Frevo do Recife:** nova homepage, painel de gestão escolar e Portal do Aluno, do Figma à produção em três dias. Depois, 21 sessões em um mês, todas abertas pelo mesmo prompt de retomada.
- **e-SUAS (módulos CREAS e PSE):** com 24 regras de negócio sem resposta, o painel passou a calcular o cronograma pela data de cada resposta. O atraso ficou visível e com dono, dos dois lados.

> O cronograma é uma responsabilidade compartilhada: a equipe implementa, o cliente responde.

## Governança

Velocidade, com responsabilidade:

- A IA escreve; pessoas decidem e aprovam.
- Chaves ficam fora do prompt, só em variável de ambiente.
- Todo merge request é revisado por outra pessoa.
- A regra é do cliente: o agente sugere, o cliente decide.
- Testes e verificações de segurança rodam antes do merge.
- A produção só sai por tag, com o deploy disparado por uma pessoa.

## O que o método não resolve

O gargalo muda de lugar. O agente acelera o código, mas infraestrutura e respostas do cliente continuam no ritmo das pessoas. A lição: abra os tickets de ambiente e envie as perguntas no primeiro dia.

---

Esteira de automação de sistemas por IA da SECTI, Prefeitura do Recife.
Acompanhe no Instagram: [@oagente.esquece](https://www.instagram.com/oagente.esquece/)
