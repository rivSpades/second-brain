# Modelo do plano — `/ai_plan`

Usado pelos Passos 6 e 7 de `SKILL.md`. O texto de cada secção diz o que lá entra; não vai para o
plano.

```markdown
# <Objectivo em poucas palavras>

**O caminho:** <o que se faz e porquê, em 2-3 frases; ou porque não usar um LLM>

## Objectivo
O que se quer, para quem, e como se sabe que resultou.

## Contexto encontrado
Factos do ambiente que pesam na decisão, com a origem (ficheiro ou resposta).
Divergências e problemas já existentes que afectem o plano.

## O que falta ao modelo
Os problemas do Passo 4.1 que existem neste caso, com a prova.

## Técnicas comparadas
Tabela com todas as do Passo 4.2: que problema resolve aqui, o que exige, veredicto, e o que
o faria mudar. As contas ficam por baixo.

## Nível de autonomia
Quem decide o próximo passo: nível escolhido (1 a 5) e padrões usados, porque o nível abaixo
não chega, porque o de cima não se justifica já, e o que faria subir.

## Raciocínio e verificação
Por passo com LLM: esforço ou método, porquê, e quem verifica a resposta. O que faria subir
ou descer.

## Imagem e vídeo
Só se o resultado for imagem ou vídeo: o que se gera e o que se faz por código ou fotografia,
degrau da escada, API ou modelo aberto (licença, dados), filtros, revisão, direitos e aviso de IA.

## O caminho sugerido
Um só, do princípio ao fim, com um diagrama; porque responde a cada ponto do pedido; e o que
se faz conforme os resultados.

## Arquitectura
Percurso de um pedido e, se houver índice ou treino, o processo à parte.

## Decisões por etapa
Só as etapas que se aplicam: parsing, chunking, indexing, pesquisa, prompt, modelo, treino,
framework, MCP, observabilidade.
Para cada uma: escolha, razão, e o que se afina com testes.

## Ferramentas e acções
Só se o sistema consultar ou alterar outros sistemas. Por ferramenta: o que faz, lê ou
altera, com que permissões, como confirma quem pede, e se espera por aprovação humana.
Limites de voltas, tokens e tempo, e quando passa a uma pessoa.

## Segurança e dados
Se for área de risco: regulação do sector e quem responde por um erro. Permissões, PII, o que
sai para terceiros (também em exemplos, erros e resultados), prompt injection, guardrails,
segredos, logs.

## Avaliação
Casos de teste concretos (incluindo um sem resposta nos dados; os inventados ficam marcados
«a substituir por casos reais», anonimizados fora de produção), métricas por ligação, metas, e quem revê. Com ferramentas ou
vários passos: tarefa cumprida, uso das ferramentas e tokens por pedido.

## Fases
Cada fase entrega algo utilizável e tem um critério para avançar. A 1.ª inclui o conjunto
de testes e a versão mais simples que responda, mesmo que ainda sem LLM. As técnicas com veredicto «mais tarde»
entram como fases condicionais, com a medição que as activa.

## Custos
Construção e operação, com as contas (tokens de raciocínio e tentativas incluídos). Sem base
para estimar, dizê-lo e não inventar.

## Riscos e pressupostos
O que pode falhar, como se detecta, o que foi assumido e o que falta decidir.

## Fontes
Documentação consultada, com a data.
```

## Revisão (Passo 7)

Não vai para o plano. Ignorar os pontos que não se aplicam (ex.: pesquisa, quando não há).

- [ ] A técnica decorre das guidelines e dos números do caso, não de preferência.
- [ ] As opções do Passo 4.2 que se aplicam ao tipo de resultado estão na tabela, com razão
      ligada ao caso e o que faria mudar o veredicto.
- [ ] O nível de autonomia é o mais baixo que resolve os pedidos esperados por inteiro.
- [ ] Cada passo com LLM tem o esforço justificado e uma forma de verificar a resposta.
- [ ] Acções que não se desfazem esperam por uma pessoa; todos os loops têm limite; cada
      ferramenta confirma quem pede.
- [ ] Há um só caminho sugerido, e responde a cada ponto do pedido.
- [ ] O plano diz o que se tenta a seguir se a primeira técnica falhar.
- [ ] Cada facto do ambiente tem origem; o resto está nos pressupostos.
- [ ] Factos que mudam não foram parar ao fine-tuning.
- [ ] Pesquisa e geração avaliam-se em separado, com casos deste domínio.
- [ ] As permissões aplicam-se na pesquisa, não na prompt.
- [ ] Modelos, preços e bibliotecas têm fonte actual ou «por confirmar».
- [ ] Nada foi implementado.
- [ ] Imagem ou vídeo: dois filtros, revisão humana, licença, direitos e aviso de conteúdo de
      IA tratados; custo por peça aproveitada.
