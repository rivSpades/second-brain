# Raciocínio — quanto deve o modelo pensar

Regras para decidir **quanta computação** gastar em cada resposta e **como verificar** se
ela está certa: do esforço por omissão a várias tentativas, pesquisa em árvore ou treino.

- **Quando ler:** escolher ou afinar reasoning models, respostas erradas ou inconsistentes
  em problemas com vários passos, self-consistency, revisão com crítica, deep research
  (ver `LOADER.md` §12).
- **Detalhe por método:** `context/llm-reasoning-detail.md`.
- **Complementa** os outros dois. São três decisões independentes **[+]**:
  `llm-adaptation.md` (o que o modelo **sabe**), `llm-agents.md` (o que o sistema **faz** e
  quem decide o passo seguinte) e este (quanto **pensa** em cada passo).
- **Fonte:** `raw/llm-reasoning/cheatsheet-modulo-4.html` (Módulo 4 do curso AI Engineer).
  Abrir só se for preciso confirmar algo.
- **Para gerar um plano:** skill `ai_plan` (`skills/ai_plan/SKILL.md`).

**O que interessa é a lógica, não o código.** Nomes de parâmetros, níveis e modelos mudam a
cada geração: confirmar na documentação actual. Precedência: regras do projecto > este
ficheiro. A política de segurança da organização é sempre vinculativa.

Os pontos marcados com **[+]** não vêm do curso: são acrescentos deste brain.

## 1 · Antes de gastar mais tokens

Pensar mais só ajuda se o problema for mesmo de raciocínio. Excluir primeiro:

| Sintoma | Causa provável | Onde se resolve |
|---|---|---|
| Resposta vaga ou ao lado | O pedido não diz objectivo, critérios e formato | A prompt |
| Faltam factos | O modelo não tem a informação, e pensar não a traz | RAG ou ferramentas |
| Tom ou formato errado | Comportamento | `llm-adaptation.md` §2 |
| Cálculo, horário ou optimização | Há um algoritmo próprio | Código: mais barato e fiável |
| Falha com muitas condições ou passos | Raciocínio | Este ficheiro, §2 |
| Ora acerta, ora erra | Variação entre respostas | Este ficheiro, §2, degrau 4 |

## 2 · A escada

Do mais barato para o mais caro. Subir um degrau **só depois de medir** que o anterior não
chega.

| Degrau | O que se faz | Passar a este se |
|---|---|---|
| 0 **[+]** | Modelo rápido, esforço baixo | Tarefa directa: classificar, resumir, traduzir. Pensar mais só atrasa |
| 1 | Reasoning model no esforço por omissão, com objectivo, critérios e formato na prompt | Há várias condições ou passos |
| 2 | Subir o nível de esforço | Falha em problemas com muitos passos |
| 3 | Gerar, verificar, corrigir, até k rondas | Há um teste, um cálculo ou uma regra que diz se está certo |
| 4 | Self-consistency (votar) ou best-of-N (pontuar) | O mesmo pedido ora sai bem, ora sai mal |
| 5 | Tree of Thoughts | É um problema de pesquisa e dá para avaliar a meio |
| 6 | Treinar o raciocínio | Milhares de casos iguais **e** um verificador automático |

**Onde começar [+]:** no 0 se a tarefa for directa, no 1 nas restantes. Se já existir um
verificador automático, juntar logo o 3, que é barato. Descer também conta: se o degrau actual
acerta sempre, experimentar o de baixo.

**Escolher por passo, não para o sistema todo [+].** Num workflow ou agente, cada chamada
tem o seu degrau: classificar com um modelo rápido, decidir com um que raciocina.

## 3 · A pergunta que mais conta

**Consigo verificar a resposta automaticamente?** Com um verificador sabe-se quando parar,
qual das tentativas escolher e, um dia, com que treinar. Por ordem de preferência:

1. **Código:** testes, executar a query, refazer a conta, validar esquema e regras.
2. **Fonte:** confirmar no documento ou sistema de origem **[+]**.
3. **Outro LLM como crítico ou juiz:** com critérios explícitos, sabendo que pode premiar o
   que soa bem.
4. **Pessoa:** decisões sensíveis, e os casos em que os outros discordam.

**Saber o que o verificador prova [+].** Uma query que corre sem erro tem a sintaxe certa, mas
pode responder a outra pergunta. O mesmo para um JSON válido ou código que compila. Para o
significado: comparar com resultados conhecidos, mostrar a interpretação a quem perguntou, ou
aprovação de uma pessoa.

Se nada disto existir, criar um verificador rende normalmente mais do que subir o esforço
**[+]**.

## 4 · Regras

1. **Os tokens de raciocínio pagam-se** como output e ocupam contexto, mesmo quando a API não
   os mostra. Contá-los no custo e na demora.
2. **Deixar espaço no limite de output**, senão o modelo gasta-o a pensar e a resposta sai
   cortada.
3. **Num reasoning model, não pedir «pensa passo a passo»:** já o faz, e pode piorar.
   Descrever o objectivo, os limites e como se sabe que está certo, em vez dos passos.
   Tentar primeiro sem exemplos.
4. **O raciocínio escrito não é uma prova.** Pode omitir o que pesou na resposta. Não serve de
   justificação perante um cliente nem de auditoria **[+]**.
5. **Rever sem feedback de fora pode piorar:** o modelo troca respostas certas por erradas.
   Com score, ficar com a **melhor** tentativa, não com a última.
6. **Votar amplifica a tendência do modelo**, boa ou má. Se ele erra mais do que acerta,
   votar piora. Medir a taxa de uma só resposta antes de votar.
7. **Votos divididos são um sinal:** passar o caso a uma pessoa.
8. **Tudo tem limite:** rondas, tentativas, tokens e tempo.
9. **Gastar conforme a dificuldade** rende mais do que gastar o mesmo em todos os pedidos.
   Um router pode mandar só os difíceis para o degrau acima **[+]**.
10. **O raciocínio não vai para o utilizador.** Separá-lo da resposta; nos registos, tratá-lo
    como conteúdo que pode ter PII **[+]**.

## 5 · Avaliação

- **20 a 50 casos próprios** com a resposta esperada, corridos antes e depois de cada mudança.
  Comparar três coisas: **qualidade, custo e tempo**. Os leaderboards servem para a lista
  curta, não para decidir.
- **O tamanho depende da meta [+].** Zero falhas em 50 casos só mostra um erro abaixo de ~6%; em
  200, abaixo de ~1,5% (95% de confiança). Metas apertadas pedem mais casos.
  Quando um erro pode fazer mal a alguém, classificar os erros por gravidade: a taxa média não
  chega **[+]**.
- Correr cada caso **várias vezes** para distinguir «erra sempre» (degraus 2 ou 3) de «erra às
  vezes» (degrau 4) **[+]**.
- Separar os casos fáceis dos difíceis: a média esconde onde o esforço compensa **[+]**.
- Medir também o **verificador**: quantas respostas certas rejeita e quantas erradas deixa
  passar **[+]**.
- Decidir pelo custo por resposta **certa**, não por resposta **[+]**.

## 6 · Exemplos de escolha

| Tarefa | Escolha |
|---|---|
| Classificar emails | Modelo rápido, esforço baixo |
| Decidir se um caso cumpre várias regras | Reasoning model, esforço médio; as regras exactas em código **[+]** |
| Gerar uma query SQL | Gerar, executar, corrigir com o erro (só leitura **[+]**); confirmar à parte se responde à pergunta **[+]** |
| Extrair um valor de um documento difícil | Self-consistency com N = 5; sem acordo, vai a uma pessoa |
| Escrever um texto sem resposta certa | Best-of-N com um LLM como juiz |
| Horário com muitas restrições | Programa de optimização; Tree of Thoughts se não der |
| Comparar fornecedores com muitas fontes | Deep research (detalhe §6) |

## Não fazer

- Subir o esforço para compensar uma prompt incompleta ou informação em falta.
- Usar o modelo e o esforço máximos em tudo «para ficar melhor».
- Votar com temperature perto de zero: as respostas saem quase iguais.
- Várias rondas de «revê a tua resposta» sem nada que verifique.
- Treinar raciocínio sem verificador automático.
