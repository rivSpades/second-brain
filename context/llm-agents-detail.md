# Agentes — detalhe por padrão

Overflow de `context/llm-agents.md` (ler esse primeiro). As ferramentas são **exemplos do
curso, todas substituíveis**; esta área muda depressa, por isso confirmar versões e estado
de manutenção na documentação actual. **[+]** marca o que não vem do curso.

## 1 · Workflows (nível 2)

O caminho é fixo; o texto não: o mesmo pedido pode dar respostas diferentes pelo mesmo
percurso. O código lê as decisões do LLM num formato fixo (etiquetas ou, melhor,
structured outputs **[+]**).

### Prompt chaining
- **Ganha-se** precisão, e vê-se em que passo falhou. **Paga-se** em chamadas e demora.
- Verificar com código entre passos e parar cedo se o resultado não servir.
- Se um passo precisar de um output mais antigo, guardá-lo; não contar que sobreviva à
  cadeia.
- Ex.: outline → verificar critérios → documento; texto livre → dados estruturados.

### Routing

| Router | Bom para |
|---|---|
| Regras if/else | Casos óbvios. Grátis e previsível |
| Classificador treinado | Muito volume, categorias estáveis |
| Embedding similarity | Pedidos escritos de muitas maneiras |
| LLM | Pedidos ambíguos. O mais flexível e o mais caro |

- Os destinos podem ser um LLM pequeno, um potente, um programa ou uma pessoa: é também
  uma forma de baixar custos.
- Ter sempre destino por omissão. Se o router se engana, o resto sai errado: medi-lo à
  parte **[+]**.
- **Limite:** escolhe um só destino. Pedidos com dois assuntos ficam a meio.

### Reflection (evaluator-optimizer)
- Um LLM gera, outro critica, com prompts diferentes. O gerador vê as tentativas
  anteriores.
- Precisa de critérios claros e de um **máximo de voltas**. Decidir o que acontece quando
  se esgotam: devolver com aviso ou passar a uma pessoa **[+]**.
- Se houver um verificador que não seja um LLM (testes, esquema), usar esse.

### Parallelization

| | Sectioning | Voting |
|---|---|---|
| Corre | Partes diferentes | A mesma tarefa várias vezes |
| Para | Rapidez | Confiança |
| O aggregator | Junta | Escolhe, conta a maioria ou dá o alerta |

O voting só faz sentido se as respostas variarem entre si.

### Orchestrator-workers
- Um LLM define as subtarefas de cada pedido, os workers fazem-nas, o central junta. É
  uma ronda só.
- Não usar se as subtarefas forem sempre as mesmas (sectioning) ou se a rapidez for
  crítica. Limitar o número de subtarefas **[+]**.

## 2 · Tool calling (nível 3)

Definir a ferramenta → dá-la a conhecer ao LLM → ele pede → o software executa → o
resultado volta ao LLM → resposta. São pelo menos **duas chamadas** ao modelo.

- Usar o parâmetro de ferramentas da API, não um formato inventado na prompt.
- Gerar as descrições a partir do código (nome, docstring, tipos).
- Validar os argumentos no software antes de executar **[+]**.
- Separar ferramentas que lêem das que alteram **[+]**.
- Devolver só o necessário: respostas enormes gastam contexto e distraem **[+]**.
- Fine-tuning para tool calling raramente é preciso em modelos recentes. Se for, LoRA num
  modelo aberto (`llm-adaptation-detail.md` §5).

## 3 · MCP

Protocolo aberto entre aplicações de IA e ferramentas. Troca M × N integrações por M + N.

- **Compensa** quando várias aplicações usam os mesmos serviços, ou já existe um servidor
  oficial. **Para uma só aplicação com ferramentas próprias, funções directas chegam
  [+]**.
- **Servidor próprio** quando os dados são teus; escreve-se uma vez para todas as
  aplicações.
- **Cuidados:** só servidores de confiança, token com o mínimo de permissões e fora do
  git, fixar a versão **[+]**. O servidor corre com as tuas credenciais.
- Um servidor stdio comunica pelo output do programa: não escrever lá mais nada.

## 4 · Multi-step agent (nível 4)

Loop: **pensar** (LLM) → **agir** (LLM pede, software executa) → **observar** (o resultado
entra no contexto). Acaba quando o objectivo está cumprido ou um limite é atingido.

| Abordagem | Ideia | Adapta-se? | Custo | Boa para |
|---|---|---|---|---|
| ReAct | Pensar e agir passo a passo | Sim, a cada passo | Médio a alto | Ponto de partida |
| ReWOO | Planear tudo, executar depois | Pouco | Baixo | Passos previsíveis, muitos pedidos |
| Reflexion | Guardar a lição das falhas | Entre tentativas | Várias tentativas | Sinal claro de sucesso, como testes |
| Tree search | Explorar caminhos e recuar | Sim, com recuo | O mais alto | Problemas difíceis onde se pode desfazer |

- **Reflection ≠ Reflexion:** a primeira melhora a resposta actual; a segunda guarda uma
  lição para as tentativas seguintes.
- Tree search não serve para acções que não se desfazem.
- **Aprovação humana:** o agente pára, guarda o estado e continua depois da decisão. Exige
  estado persistente, não só em memória **[+]**. Mostrar a quem aprova a acção exacta e a
  razão **[+]**.
- **Agente que executa código:** sempre em ambiente isolado.
- **Agente com pesquisa web:** devolver excertos, não só títulos e links, senão inventa.
  Pedir as fontes e a data actual na prompt.
- **Servir por API:** autenticação e limite de pedidos antes de abrir ao público. Cada
  pergunta custa várias chamadas.

**Custo:** cada volta reenvia o contexto acumulado, por isso os tokens crescem mais
depressa do que o número de voltas. Estimar com voltas médias **e** com o limite máximo
**[+]**.

## 5 · Multi-agent (nível 5)

| | Manager | Handoffs |
|---|---|---|
| Como | Os especialistas são ferramentas dele | A triagem passa a conversa |
| Quem responde | O manager | O especialista |
| Bom para **[+]** | Juntar resultados de várias áreas | Conversas que passam a ser de uma só área |

- **Custo de referência:** a Anthropic mediu, no seu sistema de pesquisa, ~15 vezes os
  tokens de um chat, contra ~4 vezes de um só agente, com ganho grande em pesquisa
  paralela.
- **Mau encaixe:** todos precisam do mesmo contexto, ou há muitas dependências.
- **Dificuldades:** coordenação (trabalho repetido, contradições), memória separada
  (partilhar resultados em ficheiros), erros que passam de um agente ao seguinte. Limite
  de voltas em cada agente.

## 6 · A2A

Protocolo aberto entre **agentes**, mesmo de empresas diferentes: descobrir o que o outro
faz, passar tarefas, acompanhar o estado. MCP liga um agente a ferramentas; A2A liga-o a
outro agente. Só pensar nele quando o outro lado é um agente que não controlas **[+]**.

## 7 · Stack

Para começar chegam três escolhas: **modelo**, **framework** e **observabilidade**. O
resto entra quando fizer falta.

- **Sem framework** é uma opção: os workflows são código normal com chamadas ao LLM
  **[+]**.
- **Exemplos de framework:** LangChain/LangGraph, PydanticAI, smolagents, CrewAI, e os
  SDKs da OpenAI, da Anthropic (Claude Agent SDK) e da Google (ADK).
- **Exemplos de observabilidade:** LangSmith, Langfuse, Arize Phoenix.
- Critérios: linguagem do projecto, estado persistente e aprovações, MCP, registo dos
  passos, troca de modelo, e onde ficam os dados **[+]**.

## 8 · Diagnóstico rápido

| Sintoma | Ver primeiro |
|---|---|
| Escolhe a ferramenta errada | Descrições vagas ou ferramentas parecidas |
| Argumentos errados | Tipos, exemplos na descrição, validação |
| Inventa o resultado da ferramenta | A geração não parou no pedido, ou o erro não voltou ao modelo |
| Anda às voltas | Limite, critério de fim, observações pouco úteis |
| Só trata metade do pedido | Router com um só destino: chaining, tool calling ou agente |
| Custo imprevisível | Limites; ReWOO ou workflow se os passos se repetem |
| Falha em tarefas longas | Menos passos, verificação por código entre eles |
| Agentes contradizem-se | Contexto partilhado, ou voltar a um só agente |
