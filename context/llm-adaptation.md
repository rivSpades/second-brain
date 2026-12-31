# Adaptar um LLM a um domínio específico

Regras para pôr um LLM a responder com o conhecimento, o estilo ou o
comportamento de uma empresa, produto ou ambiente concreto.

- **Quando ler:** tarefas de adaptar um LLM a um domínio — chatbot ou pesquisa
  sobre documentos internos, RAG, fine-tuning, prompts de sistema de um produto,
  avaliação de respostas (ver `LOADER.md` §10).
- **Detalhe por etapa:** `context/llm-adaptation-detail.md`.
- **Fonte:** `raw/llm-adaptation/cheatsheet-modulo-2.html` (Módulo 2 do curso AI
  Engineer). Abrir só se for preciso confirmar algo; estes dois ficheiros bastam.
- **Se o sistema também consultar outros sistemas ou executar acções:**
  `context/llm-agents.md`.
- **Se falhar em problemas com muitos passos ou condições:** `context/llm-reasoning.md`.
- **Para gerar um plano:** skill `ai_plan` (`skills/ai_plan/SKILL.md`).

**O que interessa é a lógica, não o código.** Bibliotecas e valores são exemplos;
cada caso escolhe os seus conforme a stack, os dados e as restrições do ambiente.
Precedência: regras do projecto > este ficheiro. A política de segurança da
organização é sempre vinculativa.

Os pontos marcados com **[+]** não vêm do curso: são acrescentos deste brain.

## 1 · Primeiro, o que falta ao modelo?

| O que falta | Exemplo | Caminho |
|---|---|---|
| **Conhecimento** que ele nunca viu | Política de reembolso, contactos, preços | Pôr na prompt: prompt engineering ou RAG |
| **Comportamento**: estilo, formato, tom | Responder sempre no tom da marca | Prompt engineering; se não chegar, fine-tuning |
| **Resistência a ruído** da pesquisa | Usa chunks irrelevantes que o RAG trouxe | Melhorar o Retrieval; depois RAFT |
| **Dados vivos ou acções** **[+]** | Estado de uma encomenda, pedir um reembolso | Ferramentas: `context/llm-agents.md` |

Muitos casos juntam conhecimento e comportamento. Tratar cada um em separado: as
técnicas combinam-se.

## 2 · Escolher a técnica

| | Prompt engineering | RAG | Fine-tuning |
|---|---|---|---|
| O que muda | O texto enviado | O texto enviado, só com os chunks relevantes | Os weights |
| Trabalho prévio | Quase nenhum | Construir o índice | Dados de treino e GPUs |
| Actualizar conhecimento | Editar o texto | Actualizar documento e índice | Treinar outra vez |
| Custo por pedido | Todos os documentos, sempre | Pesquisa + k chunks | O normal |
| Limite | Context window | Qualidade do Retrieval | Quantidade e qualidade dos dados |
| Bom para | Poucos documentos, protótipos | Muitos documentos, factos que mudam | Estilo, formato, comportamento |

Seguir o percurso do que falta e parar na primeira técnica que chegue **[+]**. Ao
planear ainda não há medições: escolhe-se por estimativa e a primeira fase confirma-a
contra as metas de avaliação.

**Falta conhecimento:**

1. **Prompt engineering**, se os documentos couberem folgadamente na context window e
   o custo de os enviar em todos os pedidos for aceitável. Fazer as contas ao volume real,
   com e sem prompt caching; se ficarem próximas das do RAG, decidir pelos testes **[+]**.
2. **RAG**, se não couberem, custarem demasiado por pedido ou forem muitos e mudarem com
   frequência.
3. **RAFT**, se já há RAG, o Retrieval foi afinado, e o modelo continua a deixar-se
   levar por chunks irrelevantes.

**Falta comportamento** (o RAG não se aplica):

1. **Prompt engineering:** instruções, depois exemplos (few-shot). O que for verificável
   por código (formato, regras mecânicas) valida-se por código **[+]**.
2. **Fine-tuning com LoRA**, se isso não chegar e houver centenas a milhares de pares
   entrada–resposta revistos.
3. **Full fine-tuning**, só com prova de que o LoRA não chega: ~16 bytes por parâmetro
   para treinar contra ~2 para usar (7B: ~112 GB contra ~14 GB), e uma cópia inteira do
   modelo por domínio.

Nenhuma técnica garante um resultado «sempre». Garantias vêm de validação por código ou
de revisão humana **[+]**.

## 3 · Regras

1. **Factos que mudam não vão para os weights.** Preços, políticas e contactos
   ficam em documentos, para se actualizarem sem treinar.
2. **Avaliar cada ligação em separado** (§4). Um erro a montante estraga tudo a
   jusante: parsing → chunking → indexing → pesquisa → geração.
3. **Resposta inventada? Ver primeiro os chunks recuperados.** Se o texto certo
   não veio, o problema é a pesquisa e trocar de LLM não resolve. Se veio, rever a
   prompt **[+]** ou usar um modelo mais capaz.
4. **O LLM confia no que recebe.** Não distingue sozinho documentos bons de maus.
5. **Dizer «não sei» em vez de inventar.** Num sistema de empresa, sem contexto
   útil, o modelo assume que não sabe e encaminha.
6. **Citar as fontes** usadas, com os chunks numerados na prompt.
7. **O mesmo embedding model** no índice e na pergunta. Trocar de modelo obriga a
   reindexar tudo.
8. **`chunk_size`, `chunk_overlap`, `k` e `nprobe` afinam-se com testes**, não se
   copiam de um exemplo.
9. **System prompt escondida não é secreta:** nunca lá pôr passwords nem chaves.
10. **Simples primeiro.** Pesquisa exacta enquanto for rápida; aproximada (ANN) só
    quando o volume o exigir. Se já houver full-text, serve de base de comparação para
    os vectores **[+]**. Reaproveitar a base de dados e a infraestrutura que já
    existem antes de acrescentar serviços **[+]**.

## 4 · Avaliação — definir antes de construir **[+]**

Juntar perguntas reais (anonimizadas, fora de produção) com a resposta esperada e o
documento que a contém. Sem este
conjunto não há forma de comparar técnicas nem de saber se uma mudança ajudou.

| Medida | Pergunta | Como medir |
|---|---|---|
| Context relevance | A pesquisa trouxe os chunks certos? | Hit rate, MRR, NDCG, precision@k |
| Faithfulness | A resposta respeita o contexto? | Revisão humana, fact checking, consistency checks |
| Answer relevance / correctness | A resposta está certa e serve a pergunta? | Respostas de referência + revisão humana |
| Estilo / formato **[+]** | Soa como nós e cumpre as regras? | Verificação por código, avaliação às cegas com textos reais, % de texto editado |

Sem pesquisa, a primeira linha não se aplica.

Faithfulness alta não chega: o modelo pode ser fiel a um documento errado.
Incluir no conjunto perguntas **sem resposta** nos documentos, para testar a regra 5
**[+]**.

## 5 · Sistema completo

```
pergunta → safety filtering → query expansion → Retrieval → Generation → safety filtering → resposta
                                                    ↑
documentos → parsing → chunking → indexing (à parte; repete-se quando os documentos mudam)
```

A pergunta expandida segue para o Retrieval e para a Generation. Nem todos os casos
precisam de todas as caixas; justificar as que ficarem de fora.

## 6 · Segurança e dados **[+]**

O curso cobre guardrails à entrada e à saída. Num ambiente de empresa, juntar:

- **Permissões:** filtrar por permissões do utilizador **na pesquisa**, antes de os
  chunks chegarem ao modelo. Nunca confiar na prompt para esconder informação.
  Com utilizadores anónimos, indexar só documentos aprovados como públicos.
- **Exposição ao público:** limites de uso e de custo, passagem a uma pessoa, e piloto
  restrito antes da abertura geral.
- **Prompt injection:** documentos e perguntas são dados não confiáveis. O texto
  recuperado nunca dá ordens ao modelo, e acções com efeitos exigem controlo fora
  dele.
- **Áreas de alto risco** (saúde, crédito, emprego, justiça, segurança): antes de escolher a
  técnica, verificar a regulação do sector e o AI Act, definir quem responde por um erro e
  mostrar sempre a fonte original.
- **PII:** saber que dados saem para terceiros (LLM, embeddings, OCR), com que
  retenção e em que região. Não registar PII em claro nos logs.
- **Treino:** não treinar com dados pessoais ou segredos. Ficam nos weights e não
  se apagam documento a documento.
- **Apagar:** remover ou restringir um documento tem de se reflectir no índice.
- **Segredos:** chaves em variáveis de ambiente ou secret manager.

## Não fazer

- Fine-tuning para ensinar factos que mudam.
- RAG para meia dúzia de documentos que cabem na prompt.
- Afinar a geração sem medir a pesquisa.
- Copiar os snippets, modelos ou números do curso sem confirmar que servem o caso e
  que continuam actuais.
