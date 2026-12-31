---
name: ai_plan
description: Cria um plano detalhado para adaptar um LLM a um domínio, empresa ou ambiente concreto (chatbot ou pesquisa sobre documentos internos, RAG, fine-tuning/LoRA, prompt engineering, RAFT, avaliação) ou para construir um sistema que age (workflow com LLM, tool calling, MCP, agente, multi-agent) ou que raciocina e verifica (reasoning models, deep research) ou que gera imagem e vídeo, seguindo as guidelines de ~/brain/context/ (llm-adaptation.md, llm-agents.md, llm-reasoning.md e media-generation.md) e o contexto real do projecto onde é invocada. Invoca com /ai_plan <descrição do que se quer> (ex. /ai_plan chatbot de suporte que responde com os nossos manuais). Usa também quando o utilizador pedir um plano para pôr um LLM a responder com dados, estilo ou regras da empresa, ou a consultar sistemas e executar tarefas. Só planeia, nunca implementa.
argument-hint: "[descrição do que se quer]"
---

# ai_plan — plano para adaptar um LLM ou construir um agente

Recebe a descrição do que se quer (o texto a seguir a `/ai_plan`) e devolve um plano
ajustado ao ambiente encontrado. Se a descrição vier vazia, pedir uma frase com o
objectivo e parar.

## Limites

- **Só planeia.** Não instala dependências, não cria código, não muda configuração, não
  chama APIs pagas. O único ficheiro que pode escrever é o próprio plano.
- **Genérica.** Nada de um projecto ou empresa anterior entra no plano; tudo vem da
  descrição, do ambiente actual e das respostas do utilizador.
- **Não inventa contexto.** O que não foi encontrado nem perguntado fica escrito como
  pressuposto.
- **Privacidade.** Pesquisas externas não levam nomes de clientes, dados internos nem
  segredos. O plano nunca contém credenciais nem PII.

## Passo 1 · Ler as regras

Ler sempre os três ficheiros de regras, e o detalhe das partes que se aplicam ao caso:

- `~/brain/context/llm-adaptation.md` — o que o modelo sabe e como se comporta. Detalhe:
  `llm-adaptation-detail.md`.
- `~/brain/context/llm-agents.md` — o que o sistema faz e quem decide o próximo passo.
  Detalhe: `llm-agents-detail.md`.
- `~/brain/context/llm-reasoning.md` — quanto pensa em cada passo e como se verifica.
  Detalhe: `llm-reasoning-detail.md`.

Só se o **resultado** for imagem ou vídeo, ler também `~/brain/context/media-generation.md`
(detalhe: `media-generation-detail.md`).

São a fonte de verdade da lógica: seguir a ordem de decisão e as regras que lá estão (o
«parar na primeira que chegue» aplica-se à recomendação, não à comparação do Passo 4), sem
copiar ferramentas ou valores de exemplo só por aparecerem. Se faltarem, avisar e parar.

## Passo 2 · Descobrir o ambiente (só leitura)

Procurar antes de perguntar, e anotar onde cada facto foi encontrado:

- **Regras:** `AGENTS.md`, `CLAUDE.md`, `Context.md`, `.ai/context/` do projecto; contexto
  e política de segurança da organização (via `~/brain/org-context.md`; se a rede falhar,
  dizê-lo no plano).
- **Stack e infraestrutura:** linguagens, manifests de dependências, bases de dados, filas,
  containers, deploy, CI, GPUs disponíveis.
- **IA já em uso:** SDKs, modelos, prompts, embeddings, pesquisa vectorial ou full-text.
- **Conhecimento:** onde vivem os documentos, formatos, línguas, volume, quem os actualiza
  e quem os pode ver.
- **Sistemas e acções:** APIs e operações que o sistema teria de consultar ou alterar, quem
  as pode fazer hoje, como se autentica, servidores MCP e automações existentes.
- **Risco:** o que acontece se a resposta estiver errada, quem responde por isso, e que leis se
  aplicam ao sector (confirmar no Passo 5).
- **Convenções de planos:** pasta e formato, se existirem.

Não ler valores de ficheiros `.env` nem de segredos; os nomes das variáveis em
`.env.example` bastam. Fontes que se contradizem, ou coisas descritas que não estão lá, vão
para o plano como divergência. Fora de um projecto, saltar para o Passo 3 e registar que não havia
ambiente para analisar.

## Passo 3 · Perguntar só o que muda a decisão

No máximo 4 perguntas, numa só ronda, e só sobre o que o Passo 2 não respondeu. Por ordem
de impacto (escolher as que decidem o caso, ou trocá-las, ex.: que textos, que fornecedor):

1. Que dados são, e podem sair para um serviço externo?
2. Quantos documentos, de que tamanho, e com que frequência mudam?
3. Quem usa, quantos pedidos por dia, e que latência é aceitável?
4. Que orçamento há, e quem vai operar o sistema?
5. Que acções pode o sistema fazer sozinho, e quais esperam por aprovação?

Se a resposta não alterar a técnica nem a arquitectura, não perguntar: assumir e registar.
Sem forma de perguntar (execução não interactiva), avançar com pressupostos explícitos,
escolhendo o mais prudente:

- **Dados:** separar os documentos das perguntas dos utilizadores, que podem trazer dados
  pessoais. O público pode sair; o interno sem dados pessoais, só com contrato e autorização; o
  pessoal e os segredos não saem. Se isso travar o caso, planear na mesma, com dados sintéticos
  até haver autorização, e mostrar o que a prudência custa.
- **Acções:** as que não se desfazem esperam por aprovação (`llm-agents.md` §4).

## Passo 4 · Avaliar todas as técnicas e sugerir um caminho

O percurso das guidelines decide **o que se recomenda primeiro**; não dispensa de avaliar o
resto. O utilizador tem de ver o que foi considerado e porquê.

**4.1 Separar os problemas.** Um caso costuma ter vários, e cada um pode pedir uma técnica
diferente. Dizer para cada um se existe, com a prova encontrada no Passo 2:

- **Conhecimento:** factos que o modelo não tem (separar os que mudam dos estáveis, e os de
  cada utilizador dos comuns a todos).
- **Comportamento:** tom, língua ou variante, formato, regras.
- **Uso de ferramentas:** escolher a acção certa e preencher bem os argumentos, se o sistema
  executar acções.
- **Resistência a ruído:** ignorar texto irrelevante que a pesquisa trouxe.
- **Leitura e extracção:** tirar dados de documentos, emails ou imagens para um formato fixo.
- **Raciocínio:** muitas condições ou passos, ou respostas que ora saem bem, ora mal.

**4.2 Avaliar todas as técnicas**, uma linha para cada, mesmo as que ficam de fora:

0. Sem LLM: regras, consultas, formulários, parsing, classificador treinado. Pode resolver só
   parte do caso
1. Prompt engineering (instruções, few-shot, contexto do utilizador, documentos na prompt,
   saída com esquema fixo)
2. Dados vivos obtidos de outros sistemas (se é o código ou o LLM a escolher a consulta,
   decide-se em 4.3)
3. RAG (full-text, vectorial ou híbrido)
4. Fine-tuning com LoRA
5. RAFT
6. Full fine-tuning
7. Combinações (ex.: ferramentas + LoRA para o comportamento)

Para cada uma: que problema de 4.1 resolve **neste caso**, o que exige (dados, trabalho,
hardware, custo), veredicto (**agora**, **mais tarde**, **não**) e a medição concreta que
mudaria o veredicto. «Não se aplica» sem razão ligada ao caso não conta. Fazer as contas com
os números do caso: tokens contra a context window, custo por pedido, memória para treinar
e exemplos de treino disponíveis contra os necessários.

**Imagem ou vídeo como resultado:** para essa parte, avaliar em vez da lista acima as opções de
`media-generation.md` §1 (é preciso gerar?), §2 (a escada) e §3 (API ou modelo aberto), com as
mesmas exigências. A lista acima só entra se um LLM também tiver de escrever ou responder; preço
e campanha compostos por código não contam. As opções afastadas em bloco levam uma frase.

**4.3 Escolher o nível de autonomia** (`llm-agents.md` §2). É independente da técnica: decide
quem escolhe o próximo passo.

- Listar os tipos de pedido esperados, não só o exemplo dado. Percorrer os principais do
  princípio ao fim e marcar, em cada passo, se o código o pode decidir ou se tem de ser o LLM.
- Avaliar os cinco níveis, uma linha cada, e recomendar o primeiro que resolve esses pedidos
  **por inteiro**. No nível 2, dizer que padrão. Se for o nível 1, uma frase chega.
- Do nível 3 para cima: listar as ferramentas (lê ou altera, permissões, aprovação), os
  limites e a passagem a uma pessoa. Estimar o custo com voltas médias e com o máximo.

**4.4 Escolher quanto pensar e como verificar** (`llm-reasoning.md` §2 e §3), por passo com
LLM e não para o sistema todo.

- Para cada passo: directo ou com várias condições, degrau da escada, e quem verifica (código,
  fonte, outro LLM, pessoa). Num caso só com passos directos, uma frase chega.
- Recomendar o degrau mais baixo que se espera que chegue; o seguinte é fase condicional.
- Contar no custo e na demora os tokens de raciocínio e as várias tentativas.

**4.5 Sugerir um só caminho**, feito para o que foi pedido. Não entregar um menu de caminhos
para o utilizador escolher: as avaliações de 4.2 a 4.4 servem para decidir, e o caminho pode
combinar várias técnicas por fases. Mostrar que responde a cada ponto do pedido e às
restrições dadas (ex.: fornecedor agora, máquina própria depois).

- Se o pedido traz uma solução que as regras não justificam («um agente», «o modelo mais
  forte»), dizê-lo no topo, com a diferença de custo, e como a fase 1 o pode comprovar.
- Se é absoluto («sem erros», «sempre»), dizer o que o código ou uma pessoa garantem e que taxa
  de erro o conjunto de testes consegue medir.

**4.6 Prever os desvios dentro do caminho.** É uma hipótese que a fase 1 confirma: dizer que
medição faz saltar um passo, activar a técnica seguinte ou voltar atrás, e que dados convém
começar já a juntar. «Esperar por um modelo melhor» só serve depois de esgotadas as técnicas
aplicáveis.

Se a opção sem LLM resolver tudo, dizê-lo primeiro. Se resolver uma parte, essa parte fica
sem LLM e pode ser a fase 1.

## Passo 5 · Confirmar o que muda com o tempo

Modelos, preços, limites, licenças e bibliotecas: confirmar na documentação oficial actual,
nunca de memória nem pelos exemplos do curso. Citar a fonte e a data. O que não der para
confirmar fica marcado «por confirmar». Preferir o que o projecto já usa; cada dependência
nova leva justificação. Sem fornecedor definido,
comparar 2 ou 3 opções e deixar a escolha para o conjunto de testes.

## Passo 6 · Escrever o plano

Na língua do utilizador, proporcional ao problema: um caso simples cabe em 1-2 páginas, um
complexo em 200 a 250 linhas. Juntar ou omitir secções que não se aplicam (num caso simples,
4.2 a 4.4 cabem numa só tabela), excepto **segurança** e **avaliação**, que ficam sempre.

Usar o modelo de `~/brain/skills/ai_plan/plan-template.md`.

Metas numéricas são propostas a validar com a primeira medição, e o plano deve dizê-lo.

**Onde fica:** se o projecto tiver `docs/plans/`, gravar lá, com o nome e o formato que a
pasta já usa (na falta deles, `AAAA-MM-DD-<slug>.md`), sem substituir ficheiros existentes.
Caso contrário, apresentar o plano na resposta. Se a ferramenta estiver em modo de
planeamento, usar o destino que ela indicar.

## Passo 7 · Rever antes de entregar

Percorrer a lista «Revisão» no fim de `plan-template.md` e corrigir o que falhar.

Fechar com o caminho sugerido em poucas frases, o caminho do ficheiro (se gravado) e as decisões que
dependem do utilizador. Implementar só depois de um pedido explícito.
