# Geração de imagem e vídeo com IA

Regras para escolher, integrar e verificar modelos que geram ou editam imagem e vídeo num
produto ou processo de uma empresa.

- **Quando ler:** o **resultado** é imagem ou vídeo gerado ou editado por IA (ver
  `LOADER.md` §13). Ler documentos ou imagens para extrair dados não é este caso: ver
  `llm-adaptation.md`.
- **Detalhe:** `context/media-generation-detail.md` (pedidos, parâmetros, como funcionam os
  modelos, vídeo, métricas).
- **Complementa** os ficheiros `llm-*.md`: o sistema à volta do gerador é um workflow
  (`llm-agents.md`) e o LLM que melhora o pedido segue `llm-adaptation.md`.
- **Fonte:** `raw/media-generation/cheatsheet-modulo-5.html` (Módulo 5 do curso AI Engineer).
  Abrir só se for preciso confirmar algo.
- **Para gerar um plano:** skill `ai_plan` (`skills/ai_plan/SKILL.md`).

Modelos, rankings, preços e licenças mudam quase todas as semanas: confirmar sempre.
Precedência: regras do projecto > este ficheiro. A política de segurança da organização é
sempre vinculativa. **[+]** marca o que não vem do curso.

## 1 · É preciso gerar? **[+]**

| O que se quer | Caminho |
|---|---|
| Gráficos, tabelas, diagramas com dados exactos | Código: um gerador inventa valores |
| Muitas peças iguais em que só mudam texto, preço ou foto | Modelo gráfico preenchido por código; gerar só o fundo, se preciso |
| O produto, a pessoa ou o local **reais** | Fotografia ou vídeo reais, com edição pontual |
| Produto real num cenário inventado | Gerar só o cenário, com máscara, e colar o produto original por código. Imagem de referência não chega: o modelo redesenha o produto |
| Cena, ilustração ou conceito que não existe | Gerar |

## 2 · A escada

Quase nunca se treina de raiz. Subir só quando o anterior falha nos testes (§5).

1. **Modelo pronto com um bom pedido.** Cena, sujeito, detalhes, enquadramento, limites.
2. **Editar ou dar imagens de referência**, para manter a mesma personagem, produto ou estilo.
   Descrever por palavras nunca dá duas vezes o mesmo.
3. **Fine-tuning** de um modelo aberto, com imagens próprias e direitos sobre elas.
4. **Treinar de raiz:** milhões de pares limpos e muitas GPUs. Só para quem vende modelos.

**Compor não é um degrau, é desde o início [+]:** o que tem de ser exacto (preço, campanha,
logótipo, texto legal) junta-se por código. Numa página web, o texto fica em HTML sobre a imagem;
assim muda sem gerar outra vez.

**Vídeo:** gerar primeiro a imagem inicial e depois animá-la. Acerta-se a cena barato, antes de
pagar o vídeo. Uma acção por clip de poucos segundos.

## 3 · API comercial ou modelo aberto

| | API comercial | Modelo aberto |
|---|---|---|
| Bom para | Qualidade, texto legível, começar já | Dados privados, volume, controlo de steps, seed e guidance |
| Exige | Conta, e aceitar que os dados saem | GPU (exemplos do curso: ~16 GB para imagem, ~8 GB para um vídeo pequeno) |
| Confirmar | Direitos sobre o resultado, retenção, uso para treino **[+]** | **Licença:** «aberto» nem sempre permite uso comercial |

## 4 · Regras

1. **Descrever o que se vê**, não o que se sente. Texto na imagem entre aspas, letra a letra se
   for invulgar.
2. **Uma alteração por ronda**, dizendo o que fica igual.
3. **Testar em baixo, finalizar em alto:** qualidade e resolução só sobem na versão escolhida.
4. **Guardar pedido, modelo, versão e seed** (se houver), para poder repetir.
5. **Dois filtros:** ao pedido, porque recusar é barato; e ao resultado, porque um pedido
   inocente pode dar uma imagem imprópria. O segundo vem antes de aumentar a resolução.
6. **Quem melhora o pedido não muda o sentido** nem acrescenta pessoas reais, marcas ou texto.
7. **Uma pessoa vê antes de publicar**, sempre que o resultado sai para fora **[+]**.
8. **Limites de custo por utilizador e por dia**, sobretudo em vídeo **[+]**.
9. **Gerar em segundo plano:** demora segundos a minutos. Fila, estado visível e resultado
   guardado, sem prender o pedido web **[+]**.

## 5 · Avaliação

- **Lista fixa de pedidos difíceis**, tirados do uso real: texto na imagem, contagem de objectos,
  posições relativas, mãos, a mesma personagem em várias cenas, algo que **não** pode aparecer,
  edição de uma só coisa.
- **Comparar 2 ou 3 modelos às cegas**, com várias imagens por pedido. Apontar três coisas:
  quantas estão certas, custo e tempo.
- **Taxa de aproveitamento [+]:** quantas gerações são precisas para uma publicável. O custo que
  conta é por peça **aproveitada**.
- **Métricas automáticas** (FID, Inception Score, CLIP, FVD) servem para comparar versões de um
  modelo próprio. Não substituem olhar, e o CLIP falha a contar.
- Rankings por votos: só para a lista curta.

## 6 · Direitos, pessoas e transparência

- **Licença do modelo** e dos dados usados em fine-tuning.
- **Pessoas reais, marcas e obras reconhecíveis:** podem exigir autorização. Raramente, um modelo
  devolve imagens quase iguais às de treino: conta no uso comercial.
- **Fotografias de clientes ou trabalhadores são dados pessoais [+]:** base legal e destino
  definidos antes de as enviar a terceiros.
- **União Europeia, AI Act, artigo 50:** quem fornece o sistema marca o resultado como gerado por
  IA, e quem publica deepfakes tem de o dizer. Aplica-se desde 2 de Agosto de 2026; a tolerância
  para a marcação em sistemas já no mercado terminou a 2 de Dezembro de 2026 **[+]**. Há
  excepções: confirmar o texto em vigor com quem trata da parte legal.
- Não retirar marcas de origem (marca de água, metadados) que o modelo ponha. Compor ou converter
  pode apagá-las: voltar a pôr a marca no fim **[+]**.
- **Produto real sobre fundo gerado [+]:** confirmar se é preciso avisar, e nunca enganar sobre o
  tamanho, a cor ou o que está incluído.
- **Preços e campanhas [+]:** retirar imagens com preço expirado; confirmar as regras de redução de
  preços do país e as das plataformas onde se publica (algumas recusam texto sobre a imagem).

## 7 · Sistema completo

```
pedido → filtro → melhorar o pedido → gerar em pequeno → filtro ao resultado
       → aumentar resolução → compor por código [+] → marcar como IA → revisão humana [+] → publicar
```

É um workflow em cadeia, com verificações que decidem se se avança. Se o mesmo ponto de entrada
servir texto, imagem e vídeo, um router escolhe o caminho. Justificar as peças que ficarem de
fora.

## Não fazer

- Gerar com IA números, gráficos ou texto legal dentro da imagem.
- Mostrar como fotografia do produto uma imagem que não corresponde ao que se vende **[+]**.
- Pagar vídeo antes de acertar a imagem inicial.
- Escolher pelo ranking sem testar com os pedidos próprios.
- Abrir a utilizadores um gerador sem os dois filtros.
