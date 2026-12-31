# Raciocínio — detalhe por método

Overflow de `context/llm-reasoning.md` (ler esse primeiro). Os números vêm dos papers, com os
modelos da altura: servem para comparar ideias, não para prever resultados. **[+]** marca o
que não vem do curso.

## 1 · Usar um reasoning model

Escreve um raciocínio antes da resposta: tenta, verifica, recua. Ganha em matemática, código,
planeamento e análise com muitas condições; não compensa em tarefas directas.

- **Esforço:** quase todos os fornecedores têm um parâmetro com níveis (na OpenAI
  `reasoning.effort`, no Claude `effort`, no Gemini `thinkingLevel`). Nomes, níveis e valor por
  omissão mudam com o modelo: confirmar. Começar no valor por omissão e medir.
- **Modelos abertos:** o raciocínio costuma vir entre etiquetas (`<think>`) e tem de ser
  filtrado.
- **Prompt:** objectivo, contexto, limites, «está certo quando…», formato da resposta.
- **Modelos sem raciocínio próprio** (sobretudo pequenos e locais): aí sim, Chain-of-Thought,
  com a frase «Let's think step by step» ou com exemplos resolvidos. Um passo errado contamina
  os seguintes.

## 2 · Várias respostas em paralelo

Gerar N respostas independentes e ficar com uma.

| | Votação (self-consistency) | Juiz ou reward model (best-of-N) | Verificador |
|---|---|---|---|
| Serve para | Resposta curta e comparável | Texto livre, planos, tom | Código, SQL, cálculos, formato |
| Precisa de | Formato fixo, para contar votos | Critérios e um modelo que avalie | Um teste ou uma regra |
| Risco | A maioria pode estar errada | Premiar o que soa bem | Só vê o que o teste cobre |

**Quantas?** Probabilidade de a maioria acertar, no caso simplificado de respostas
independentes com erros coincidentes:

| Uma resposta acerta | N = 5 | N = 11 | N = 21 |
|---|---|---|---|
| 80% | 94% | 99% | ~100% |
| 60% | 68% | 75% | 83% |
| 40% | 32% | 25% | 17% |

- O ganho por resposta extra diminui; o custo sobe sempre igual. Começar com N = 5 **[+]**.
- Exige variação entre respostas: temperature acima de zero. Nem todos os reasoning models a
  deixam mudar.
- Votam as respostas finais, normalizadas, não os raciocínios.

## 3 · Rever em sequência

Gerar → criticar → melhorar, até k rondas. É o padrão Reflection de `llm-agents-detail.md` §1.

- **A qualidade da crítica decide tudo.** «Melhora a resposta» não chega: a crítica deve indicar
  onde está o erro, porquê e o que falta, e poder dizer «sem problemas».
- Pergunta original, rascunho e crítica voltam sempre à prompt.
- Havendo teste, o resultado do teste substitui a crítica.
- **Intrinsic** (sem feedback de fora): não se sabe se melhorou. **Extrinsic** (com score ou
  teste): guarda-se a melhor tentativa.

**Sequencial ou paralelo?** Pergunta fácil: a primeira resposta está perto, rever chega.
Difícil: misturar, porque a primeira ideia pode estar errada de raiz.

## 4 · Tree of Thoughts

Abrir vários ramos, avaliar cada um a meio e continuar só nos melhores. Decidir três peças:

| Peça | Pergunta |
|---|---|
| Pensamento | Qual é o tamanho de um passo? |
| Avaliador | Quem diz se o ramo promete? De preferência, código |
| Pesquisa | Em largura (guardar os melhores de cada nível) ou em profundidade (seguir e recuar) |

- Custa 5 a 100 vezes os tokens do Chain-of-Thought. Fazer a conta das chamadas antes:
  profundidade, ramos e quantos se guardam.
- Só compensa se der para avaliar a meio. Se houver um algoritmo próprio, usar esse.
- Não confundir com o Tree search de agentes (`llm-agents-detail.md` §4): ali os ramos são
  acções, e há acções que não se desfazem.

## 5 · Treinar o raciocínio

Paga-se uma vez no treino em vez de em cada resposta. Raramente é o caminho numa empresa
**[+]**: exige milhares de casos iguais, verificador automático e capacidade de treino.

| Método | Ideia | Atenção |
|---|---|---|
| STaR | Treinar com os raciocínios do próprio modelo que chegaram à resposta certa | Um raciocínio errado que acerte por acaso entra nos dados |
| RL com reward model ou regras | Reforçar as respostas com score alto | Reward hacking: aprende a agradar ao avaliador. Regras verificáveis resistem melhor |
| Self-correction (SCoRe) | Treinar a revisão, premiando corrigir e castigando estragar | Treino em duas fases; só com um dataset fixo de revisões não chega |
| Meta-CoT | Treinar com as tentativas e os recuos | Proposta de enquadramento, não receita testada |

**Avaliar o resultado ou os passos?**

| | ORM (resultado) | PRM (cada passo) |
|---|---|---|
| Vantagem | Barato, automático | Diz onde está o erro |
| Desvantagem | Não vê raciocínios errados que acertam | Caro, e difícil de definir o que é um passo |

A mesma ideia serve sem treino: pedir a um LLM que avalie passo a passo e indique o primeiro
errado. Útil para diagnosticar **[+]**.

Antes de treinar raciocínio, comparar com um modelo melhor ou com mais esforço no volume real
**[+]**.

## 6 · Deep research

Reasoning models + ferramentas: um sistema que pesquisa, lê, decide o que falta e escreve um
relatório com fontes. Junta este ficheiro a `llm-agents.md`.

| Peça | O que faz |
|---|---|
| Prompt rewriter | Fecha o pedido: pergunta, âmbito, datas, subperguntas, fontes, formato. Pergunta ao utilizador se faltar algo que mude o resultado |
| Manager | Divide em partes independentes, distribui, junta |
| Agentes de pesquisa | Pesquisam e lêem, cada um com o seu contexto, e devolvem notas com links |
| Escrita | Usa só as notas, cita, e diz o que falta ou é incerto |

- **Quando:** perguntas largas, muitas fontes, partes independentes. Para um facto, uma pesquisa
  chega. Vários agentes gastam cerca de 15 vezes os tokens de um chat.
- **Confirmar as fontes** que sustentam a conclusão: a página citada pode não dizer o que lhe é
  atribuído.
- **Segurança:** uma ferramenta que abre qualquer endereço corre sem acesso à rede interna. O
  conteúdo da web é informação, não são ordens. Não pôr dados internos nas pesquisas **[+]**.
- **Fontes internas:** a mesma estrutura serve com RAG no lugar da web, respeitando as permissões
  de quem pergunta **[+]**.

## 7 · Contas

`custo por resposta = tokens de entrada + (raciocínio + resposta) ao preço de output`, vezes:

| Método | Multiplicador |
|---|---|
| Esforço mais alto | Mais tokens de raciocínio: medir **[+]** |
| Self-consistency, best-of-N | N gerações, mais o juiz |
| Revisão | k gerações, mais as críticas. A entrada cresce em cada ronda **[+]** |
| Tree of Thoughts | Todas as propostas e avaliações |

**Demora [+]:** em paralelo conta a resposta mais lenta; em sequência somam-se todas. Com uma
pessoa à espera, isso pode decidir mais do que o custo.

## 8 · Diagnóstico rápido

| Sintoma | Ver primeiro |
|---|---|
| Resposta cortada ou vazia | Limite de output gasto a pensar |
| Erra sempre da mesma maneira | Prompt, informação em falta, esforço. Votar não resolve |
| Ora acerta, ora erra | Self-consistency; critérios mais claros na prompt |
| Piora ao rever | Falta feedback de fora; guardar a melhor tentativa |
| Votos sempre iguais | Temperature demasiado baixa |
| Lento e caro sem ganho | Tarefa directa: descer o esforço ou o modelo |
| Conclusão certa com raciocínio errado | Acertou por acaso: verificar os passos |
