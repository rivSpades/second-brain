# Adaptar um LLM — detalhe por etapa

Overflow de `context/llm-adaptation.md` (ler esse primeiro). Opções e trade-offs de
cada etapa. As ferramentas são **exemplos do curso, todas substituíveis**; confirmar
versões, preços e estado de manutenção na documentação actual antes de propor.
**[+]** marca o que não vem do curso.

## 1 · Prompt engineering

Uma prompt tem **system prompt** (papel, regras, exemplos) e **user prompt** (a
pergunta).

| Técnica | O que faz | Quando |
|---|---|---|
| Zero-shot | Só instrução e formato de saída | Ponto de partida |
| Few-shot | Exemplos do output pretendido | Formato ou estilo que a instrução não fixa |
| Chain-of-thought | Raciocínio escrito antes da resposta | Contas e vários passos. Redundante em modelos de raciocínio (`llm-reasoning.md` §4); pouco útil em modelos pequenos |
| Role-specific | Atribui um papel | Tom, vocabulário, nível de detalhe |
| User-context | Língua, local, data, plano do utilizador | Respostas personalizadas. O modelo não sabe a data actual |
| Algorithmic optimization | Procura a melhor prompt por algoritmo | Já existe um conjunto de testes |

**Limite:** os documentos vão em todos os pedidos. Estimar
`nº de documentos × tokens médios` e comparar com a context window e com o custo por
pedido (1000 × 2000 = 2 milhões de tokens por pergunta). Prompt caching pode baixar
esse custo **[+]**. O número de tokens depende do tokenizer: medir uma amostra com o
modelo escolhido **[+]**.

**Few-shot na prática [+]:** começar com poucos exemplos variados; não os repetir no
conjunto de testes; dizer que servem só para a forma, para não passarem factos para a
resposta.

## 2 · RAG — construir o índice

### 2.1 Parsing

Detectar o layout → extrair o texto de cada bloco → devolver uma estrutura.

| Método | Quando | Exemplos |
|---|---|---|
| Rule-based | O texto já está no ficheiro: HTML, DOCX, PDF digital | dedoc |
| AI-based (layout + OCR) | Digitalizações, layouts complexos | Layout Parser |

Validar à mão uma amostra, sobretudo tabelas **[+]**.

### 2.2 Chunking

| Método | A favor | Contra |
|---|---|---|
| Tamanho fixo | Simples | Corta frases a meio |
| Regex / pontuação | Respeita as frases | Não percebe o significado |
| Estrutura (HTML, Markdown, cabeçalhos) | Cada chunk é uma secção com um assunto; o mais usado | Precisa de documentos estruturados |

- Documentos estruturados: cortar nos cabeçalhos. Texto genérico: corte recursivo
  (parágrafo → linha → espaço), que atenua o defeito do tamanho fixo.
- Pequeno demais perde contexto; grande demais traz ruído. O overlap protege as ideias
  que caem na fronteira.
- Guardar metadados em cada chunk: documento e secção; e também data, versão e
  permissões **[+]**.

### 2.3 Indexing

| Método | Pesquisa por | Nota |
|---|---|---|
| Keyword / full-text | Palavras | Rápido; falha quando a pergunta usa outras palavras. Bom para códigos, referências e nomes **[+]** |
| Vector-based | Significado | O mais usado |
| Knowledge graph | Entidades e relações | Casos específicos |

Combinar keyword e vector (pesquisa híbrida) quando houver termos exactos e linguagem
natural **[+]**. Com perguntas numa língua e documentos noutra, o full-text falha: são
precisos embeddings multilingues ou tradução da pergunta **[+]**.

**Embedding model:** por API (ex.: OpenAI) ou local (ex.: Sentence Transformers), se os
dados não puderem sair. Comparar no ranking MTEB, coluna Retrieval; se os documentos não
forem em inglês, usar a tabela multilingual. Confirmar com os documentos reais.

**Imagens:** (1) image embedding com text encoder no mesmo espaço (ex.: CLIP), num índice
próprio; ou (2) descrever a imagem em texto e indexar essa caption como um chunk normal.

## 3 · RAG — pesquisar

A pergunta passa pelo mesmo embedding model do índice e devolve os `k` chunks mais
próximos.

| Pesquisa | Quando | Trade-off |
|---|---|---|
| Exacta | Por omissão, enquanto a latência servir | Compara com todos os vectores |
| ANN — clusters (ex.: IVF) | Muito volume | `nprobe` maior: mais exacto, mais lento |
| ANN — grafo (ex.: HNSW) | Muito volume | Mais rápida, um pouco menos exacta |
| ANN — LSH, árvores | Casos específicos | Idem |

- O Faiss é uma biblioteca, não uma base de dados. Se o projecto já tiver uma base de
  dados com pesquisa vectorial (ex.: PostgreSQL com pgvector), avaliar essa primeiro
  **[+]**.
- **Query expansion:** reescrever perguntas curtas ou mal escritas antes da pesquisa.
  Custa uma chamada extra ao modelo **[+]**.
- **Conversas com várias mensagens:** reescrever a pergunta de seguimento com o contexto
  da conversa antes de pesquisar, e manter a original na Generation **[+]**.

## 4 · Generation

É prompt engineering com os chunks no lugar dos documentos todos. A prompt leva:

1. Papel do assistente.
2. Regras: usar só os resultados fornecidos, ser conciso, responder na língua da
   pergunta, dizer que não sabe quando não houver resposta.
3. Como citar, com um exemplo.
4. Perfil do utilizador, se for relevante.
5. A pergunta e os chunks numerados.

**LLM por API ou local (ex.: Ollama):** decidir por sensibilidade dos dados, qualidade nas
perguntas de teste, custo, latência e capacidade de operar o serviço **[+]**. Comparar 2 ou 3 modelos no
conjunto de testes e ficar com o mais barato que cumpra as metas **[+]**.

## 5 · Fine-tuning

**Dados:** converter os documentos em pares pergunta–resposta. Treinar com o texto em
bruto ensina a continuar o texto, não a responder. São precisos centenas ou milhares de
pares, que podem ser gerados com um LLM e revistos por pessoas. Separar um conjunto de
teste que não entra no treino **[+]**.

| Técnica | Ideia | Nota |
|---|---|---|
| LoRA | Duas matrizes finas em paralelo com as linear layers | Escolha por omissão. Com merge, zero latência extra; ficheiro pequeno; um por cliente sobre o mesmo modelo base |
| Adapters | Módulo pequeno em cada transformer block | Acrescenta latência |
| Outras PEFT | Prompt tuning, activation scalers, bias-only, sparse deltas | Menos usadas |
| Full | Todos os weights | Caro; uma cópia do modelo por domínio |

Escolhas do LoRA: rank `r` (8, 16, 64: mais alto, mais capacidade e mais parâmetros),
`lora_alpha` (escala) e `target_modules`. Biblioteca de exemplo: Hugging Face PEFT.
Confirmar que o modelo escolhido permite fine-tuning e com que licença **[+]**.

**RAFT:** fine-tuning com exemplos no formato da prompt do RAG. Cada exemplo mistura o
documento certo (*golden*) com irrelevantes (*distractors*), e a resposta-alvo usa e cita
só o certo. Treinar só com o golden não prepara o modelo para o ruído real.

## 6 · Avaliação

| Métrica | O que mede |
|---|---|
| Hit rate | Fracção das perguntas em que o chunk certo vem nos `k` |
| MRR | Média de 1 / posição do chunk certo (0 se não vier) |
| NDCG | Relevantes no topo, com desconto mais suave pela posição |
| Precision@k | Fracção dos `k` chunks que é relevante |
| BLEU / ROUGE / METEOR | Palavras em comum com a referência; penalizam respostas certas escritas de outra forma |

- Exemplo com `k = 3` e o chunk certo em 1.º, em 2.º e ausente: hit rate 0,67; MRR 0,5.
- Mudar **uma variável de cada vez** (chunk, embedding model, `k`) e comparar no mesmo
  conjunto **[+]**.
- Um LLM como avaliador ajuda à escala, mas precisa de ser calibrado com revisão humana
  **[+]**.
- Em produção: recolher feedback e juntar as falhas reais ao conjunto de testes **[+]**.

## 7 · Diagnóstico rápido

| Sintoma | Ver primeiro |
|---|---|
| Resposta inventada | O chunk certo foi recuperado? |
| Chunk certo não vem | Parsing, chunking, embedding model, `k`, query expansion |
| Chunk certo vem, resposta errada | Prompt, ruído nos chunks, capacidade do modelo |
| Resposta certa mas desactualizada | Reindexação quando os documentos mudam |
| Tom ou formato inconsistente | Few-shot; validação por código **[+]**; depois LoRA |
| Custo por pedido alto | Tokens enviados: `k`, tamanho do chunk, documentos fixos na prompt |
