---
name: ai_plan
description: Cria um plano detalhado para adaptar um LLM a um domínio, empresa ou ambiente concreto (chatbot ou pesquisa sobre documentos internos, RAG, fine-tuning/LoRA, prompt engineering, RAFT, avaliação), seguindo as guidelines de ~/brain/context/llm-adaptation.md e o contexto real do projecto onde é invocada. Invoca com /ai_plan <descrição do que se quer> (ex. /ai_plan chatbot de suporte que responde com os nossos manuais). Usa também quando o utilizador pedir um plano para pôr um LLM a responder com dados, estilo ou regras da empresa. Só planeia, nunca implementa.
argument-hint: "[descrição do que se quer]"
---

# ai_plan — plano para adaptar um LLM a um ambiente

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

Ler `~/brain/context/llm-adaptation.md` e `~/brain/context/llm-adaptation-detail.md`. São
a fonte de verdade da lógica: seguir a ordem de decisão e as regras que lá estão, sem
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
- **Convenções de planos:** pasta e formato, se existirem.

Não ler valores de ficheiros `.env` nem de segredos; os nomes das variáveis em
`.env.example` bastam. Fontes que se contradizem, ou coisas descritas que não estão lá, vão
para o plano como divergência. Fora de um projecto, saltar para o Passo 3 e registar que não havia
ambiente para analisar.

## Passo 3 · Perguntar só o que muda a decisão

No máximo 4 perguntas, numa só ronda, e só sobre o que o Passo 2 não respondeu. Por ordem
de impacto (trocar pelas que decidem o caso, ex.: que textos, que fornecedor):

1. Que dados são, e podem sair para um serviço externo?
2. Quantos documentos, de que tamanho, e com que frequência mudam?
3. Quem usa, quantos pedidos por dia, e que latência é aceitável?
4. Que orçamento há, e quem vai operar o sistema?

Se a resposta não alterar a técnica nem a arquitectura, não perguntar: assumir e registar.
Sem forma de perguntar (execução não interactiva), avançar com pressupostos explícitos,
escolhendo o mais prudente quando envolver dados: só sai para terceiros o que for público.

## Passo 4 · Escolher a técnica

1. Separar o que falta ao modelo: conhecimento, comportamento ou resistência a ruído.
2. Seguir o percurso correspondente das guidelines e parar na primeira técnica que, por
   estimativa, chega. É uma hipótese: a fase 1 do plano confirma-a.
3. Fazer as contas com os números do caso: tokens dos documentos contra a context window,
   custo por pedido, memória se houver treino.
4. Dizer porque ficaram de fora as outras e **que resultado faria mudar de técnica**.

Se um LLM não for a melhor solução (uma pesquisa simples, uma FAQ ou uma regra
resolvem), dizê-lo primeiro.

## Passo 5 · Confirmar o que muda com o tempo

Modelos, preços, limites, licenças e bibliotecas: confirmar na documentação oficial actual,
nunca de memória nem pelos exemplos do curso. Citar a fonte e a data. O que não der para
confirmar fica marcado «por confirmar». Preferir o que o projecto já usa; cada dependência
nova leva justificação. Sem fornecedor definido,
comparar 2 ou 3 opções e deixar a escolha para o conjunto de testes.

## Passo 6 · Escrever o plano

Na língua do utilizador, proporcional ao problema: um caso simples cabe em 1-2 páginas, um
complexo em cerca de 200 linhas. Juntar ou omitir
secções que não se aplicam, excepto **segurança** e **avaliação**, que ficam sempre.

```markdown
# <Objectivo em poucas palavras>

**Recomendação:** <técnica e porquê, em 2-3 frases; ou porque não usar um LLM>

## Objectivo
O que se quer, para quem, e como se sabe que resultou.

## Contexto encontrado
Factos do ambiente que pesam na decisão, com a origem (ficheiro ou resposta).
Divergências e problemas já existentes que afectem o plano.

## Decisão
Técnica escolhida, contas feitas, alternativas rejeitadas, e o que faria mudar.

## Arquitectura
Percurso de um pedido e, se houver índice ou treino, o processo à parte.

## Decisões por etapa
Só as etapas que se aplicam: parsing, chunking, indexing, pesquisa, prompt, modelo, treino.
Para cada uma: escolha, razão, e o que se afina com testes.

## Segurança e dados
Permissões, PII, o que sai para terceiros, prompt injection, guardrails, segredos, logs.

## Avaliação
Casos de teste concretos (incluindo um sem resposta nos dados; os inventados ficam marcados
«a substituir por casos reais»), métricas por ligação, metas, e quem revê.

## Fases
Cada fase entrega algo utilizável e tem um critério para avançar. A 1.ª inclui o conjunto
de testes e a versão mais simples que responda.

## Custos
Construção e operação, com as contas. Sem base para estimar, dizê-lo e não inventar.

## Riscos e pressupostos
O que pode falhar, como se detecta, o que foi assumido e o que falta decidir.

## Fontes
Documentação consultada, com a data.
```

Metas numéricas são propostas a validar com a primeira medição, e o plano deve dizê-lo.

**Onde fica:** se o projecto tiver `docs/plans/`, gravar lá, com o nome e o formato que a
pasta já usa (na falta deles, `AAAA-MM-DD-<slug>.md`), sem substituir ficheiros existentes.
Caso contrário, apresentar o plano na resposta. Se a ferramenta estiver em modo de
planeamento, usar o destino que ela indicar.

## Passo 7 · Rever antes de entregar

Ignorar os pontos que não se aplicam ao caso (ex.: pesquisa, quando não há).

- [ ] A técnica decorre das guidelines e dos números do caso, não de preferência.
- [ ] Cada facto do ambiente tem origem; o resto está nos pressupostos.
- [ ] Factos que mudam não foram parar ao fine-tuning.
- [ ] Pesquisa e geração avaliam-se em separado, com casos deste domínio.
- [ ] As permissões aplicam-se na pesquisa, não na prompt.
- [ ] Modelos, preços e bibliotecas têm fonte actual ou «por confirmar».
- [ ] Nada foi implementado.

Fechar com a recomendação numa frase, o caminho do ficheiro (se gravado) e as decisões que
dependem do utilizador. Implementar só depois de um pedido explícito.
