# Agentes e sistemas agênticos

Regras para decidir **quanta autonomia** dar a um LLM: de uma chamada simples a
vários agentes que consultam sistemas e executam acções.

- **Quando ler:** tarefas com ferramentas (tool calling), MCP, workflows com LLM,
  agentes, multi-agent ou A2A (ver `LOADER.md` §11).
- **Detalhe por padrão:** `context/llm-agents-detail.md`.
- **Quanto pensar em cada passo e como verificar:** `context/llm-reasoning.md`.
- **Complementa** `context/llm-adaptation.md`. São decisões independentes
  **[+]**: esse ficheiro trata do que o modelo **sabe e como se comporta** (prompt,
  RAG, fine-tuning); este trata do que ele **faz e quem decide o próximo passo**. Um
  agente pode usar RAG como ferramenta; um RAG pode não ter agente nenhum.
- **Fonte:** `raw/llm-agents/cheatsheet-modulo-3.html` (Módulo 3 do curso AI
  Engineer). Abrir só se for preciso confirmar algo.
- **Para gerar um plano:** skill `ai_plan` (`skills/ai_plan/SKILL.md`).

**O que interessa é a lógica, não o código.** Frameworks, SDKs e números são exemplos
que mudam depressa. Precedência: regras do projecto > este ficheiro. A política de
segurança da organização é sempre vinculativa.

Os pontos marcados com **[+]** não vêm do curso: são acrescentos deste brain.

## 1 · Quem faz o quê

O LLM só escreve texto: decide e **pede**. O **software** à volta executa, guarda a
memória, impõe os limites e decide quando parar. Tudo o que tem de ser garantido
(permissões, limites, aprovações) fica no software, nunca só na prompt.

## 2 · Escolher o nível

A diferença entre níveis não é a inteligência do modelo: é quem decide o caminho.
Começar em cima e parar no primeiro «sim».

| Nível | Quem decide o caminho | Serve quando |
|---|---|---|
| 1 · Simple processor | Ninguém: uma chamada | Uma boa prompt chega |
| 2 · Workflow | O programador, no código | Os passos são sempre os mesmos |
| 3 · Tool caller | O LLM escolhe a ferramenta | Falta informação actual ou uma acção, e bastam uma ou duas ferramentas |
| 4 · Multi-step agent | O LLM decide cada passo e quando acabar | O número de passos é imprevisível e depende do que se vai descobrindo |
| 5 · Multi-agent | Um manager ou a triagem | Um só agente, levado ao limite, já não dá conta |

Subir de nível traz adaptabilidade e paga-se em custo, demora, previsibilidade e
dificuldade de corrigir. Um sistema pode misturar níveis: um workflow com um passo que é
um agente **[+]**.

**Como contar [+]:**

- Contam os passos do **sistema**, não as chamadas ao LLM: ler, extrair com uma chamada,
  conferir e gravar é um workflow. Nível 1 é só pedir e mostrar a resposta.
  Um RAG simples (pesquisar, responder, conferir) é uma cadeia de nível 2.
- Um ramo conhecido de antemão e decidido por código («se atrasada, propor reembolso»)
  continua a ser workflow.
- Julgar pelo **conjunto de pedidos esperados**, não por um exemplo. Se os pedidos se
  listam em poucos percursos, workflow; se são abertos, misturam assuntos ou aparecem
  sempre casos novos, nível 3 ou 4. Um exemplo isolado cabe quase sempre num `if`.

**Antes de subir, confirmar que não chega [+]:**

- **1 → 2:** a prompt única falha por ter tarefas a mais?
- **2 → 3:** o LLM tem de decidir **se** e **que** ferramenta usar? Se o percurso for fixo e
  só variarem os parâmetros (ou a query gerada), o código faz a chamada e continua a ser
  workflow.
- **3 → 4:** o passo seguinte depende do resultado do anterior de formas que não dá para
  escrever todas em código?
- **4 → 5:** a prompt tem ramos a mais, ou o agente confunde ferramentas parecidas,
  mesmo depois de melhorar as descrições?

## 3 · Padrões de workflow (nível 2)

| Padrão | Usar quando |
|---|---|
| Prompt chaining | A tarefa parte-se em passos fixos, cada um com o output do anterior |
| Routing | Há categorias bem distintas, mais bem tratadas em separado |
| Reflection (gerar + criticar) | Há critérios claros para avaliar o resultado |
| Parallelization | Partes independentes (rapidez) ou várias opiniões (confiança) |
| Orchestrator-workers | As subtarefas só se conhecem ao ver o pedido |

Combinam-se entre si. O detalhe e os custos estão em `llm-agents-detail.md` §1.

## 4 · Regras

1. **O nível mais simples que resolve.** Agente onde um workflow chega é custo e risco
   sem ganho.
2. **Dados vivos ou de um utilizador vêm de uma ferramenta**, não de RAG nem dos
   weights: estado de uma encomenda, saldo, stock **[+]**.
3. **Todos os loops têm limite:** voltas, tokens e tempo. Nunca confiar no valor por
   omissão do framework.
4. **Acções que não se desfazem esperam por uma pessoa:** pagar, enviar, apagar,
   cancelar. Consultar pode ser automático, e criar um rascunho ou uma proposta interna
   também **[+]**. A aprovação pode ser por lote, se cada caso já vier conferido **[+]**.
5. **Permissões mínimas por ferramenta**, e a ferramenta confirma **quem pede**. A
   identidade vem da sessão autenticada, nunca de um argumento escrito pelo LLM **[+]**.
6. **O que uma ferramenta devolve é informação, não são ordens.** Páginas, emails e
   documentos podem trazer prompt injection.
7. **O LLM escolhe a ferramenta pela descrição.** Nome, descrição e tipos claros,
   gerados do código para não ficarem desactualizados. Poucas ferramentas distintas são
   melhores que muitas parecidas **[+]**.
8. **Erros voltam ao modelo em texto útil** («sem resultados», «serviço em baixo»), para
   ele não inventar. Se o LLM for externo, sem dados que não possam sair: erros e resultados
   também os trazem **[+]**.
9. **Verificar com código sempre que der:** testes, esquemas e regras são mais fiáveis
   do que um LLM a avaliar outro.
10. **Haver sempre saída:** destino por omissão no router, passagem a uma pessoa quando
    o agente falha várias vezes.
11. **Registar cada passo.** Sem observabilidade não se mede nem se corrige nada. Sem
    PII nem segredos em claro nos registos **[+]**.

## 5 · Avaliação

Ver a resposta não chega: contam também o caminho e o custo.

| Medida | Pergunta |
|---|---|
| Task success rate | A tarefa ficou feita? |
| Tool execution success rate | Ferramenta certa, argumentos certos, sem erro? |
| Token consumption | Quantos tokens por pedido, em média? |
| Observability | Consigo ver cada passo? (condição para medir as outras) |

- **Os erros acumulam-se:** com 95% de acerto por passo, 10 passos dão ~60%; com 99%,
  ~90% (passos independentes, sem correcção). Menos passos vale mais que passos mais
  espertos.
- **Conjunto próprio:** algumas dezenas de pedidos reais com o resultado esperado,
  corridos sempre que mudar o modelo, a prompt ou uma ferramenta. Vale mais do que um
  leaderboard.
- Dados reais fora de produção só anonimizados; senão, casos sintéticos **[+]**.
- Incluir pedidos com dois assuntos, ferramentas que falham, acções que devem ser
  recusadas e tentativas de prompt injection **[+]**.
- Se o agente também pesquisar documentos, medir o Retrieval à parte
  (`llm-adaptation.md` §4).

## 6 · Antes de pôr em produção

- [ ] Limite de voltas, tokens e tempo
- [ ] Aprovação humana antes de acções que não se desfazem
- [ ] Permissões mínimas e identidade verificada em cada ferramenta
- [ ] Registo de todos os passos
- [ ] Testes com pedidos reais
- [ ] Guardrails à entrada e à saída
- [ ] Passagem a uma pessoa
- [ ] Acções repetíveis sem efeito duplo: um pedido repetido não paga duas vezes **[+]**
- [ ] Dados privados, conteúdo não confiável e envio para fora não se juntam no mesmo
      agente sem controlo no meio **[+]**
- [ ] Forma de desligar depressa **[+]**

## Não fazer

- Agente para um processo com passos conhecidos.
- Multi-agent antes de levar um só agente ao limite.
- Pôr limites, permissões ou aprovações só na system prompt.
- Dar ao agente uma credencial de administrador «para simplificar».
- MCP ou A2A sem haver várias aplicações ou agentes a ligar **[+]**.
- Escolher o modelo por um leaderboard ou pelos números dos papers.
