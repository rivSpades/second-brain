# Geração de imagem e vídeo — detalhe

Overflow de `context/media-generation.md` (ler esse primeiro). Modelos e números são exemplos do
curso, de Dezembro de 2026. **[+]** marca o que não vem do curso.

## 1 · Estrutura dos pedidos

| Pedido | Campos |
|---|---|
| Imagem nova | Cena · sujeito e o que faz · materiais, cores, luz, técnica · plano, ângulo, espaço livre, proporção · texto exacto entre aspas · limites |
| Editar | «Muda apenas: …» e «Mantém exactamente igual: …» |
| Vídeo | Sujeito · uma só acção, com princípio e fim · contexto · câmara · enquadramento e ambiente · som |
| Animar uma imagem | Só o movimento: a imagem já dá sujeito, cena e estilo |

**LLM a melhorar o pedido:** manter tudo o que foi dito, juntar só o que falta (cenário, luz,
enquadramento, câmara), sem pessoas reais, marcas ou texto. Pedir formato fixo e confirmar que o
texto não chega cortado ao gerador. Guardar o pedido original e o reescrito **[+]**.

## 2 · Parâmetros

| Parâmetro | Efeito | Ponto de partida |
|---|---|---|
| Steps | Passos a tirar ruído | 20 a 50; modelos turbo, menos de 10 |
| Seed | Fixa o ruído inicial | Fixar ao comparar qualquer outra coisa |
| Guidance scale | Fidelidade ao pedido contra variedade | O valor do modelo; alta de mais estraga |
| Quality, size | Detalhe e dimensão | Baixo nos testes, alto no final |

As APIs comerciais escondem quase todos. Ao comparar, mudar um parâmetro de cada vez com a mesma
seed.

## 3 · As quatro famílias

| | Como gera | A favor | Contra | Hoje |
|---|---|---|---|---|
| VAE | Descomprime um ponto ao acaso | Rápido, treino estável | Imagens desfocadas | Dentro dos outros, a comprimir |
| GAN | Um cria, outro julga | Um só passo, nítido, edição de caras | Treino instável, repete resultados | Nichos de velocidade e edição |
| Auto-regressive | Um pedaço de cada vez, como um LLM | Texto entra de forma natural | Lento | Modelos que partem de texto |
| Diffusion | Tira ruído aos poucos | Qualidade e novidade | Vários passos | A mais comum nos modelos abertos |

As famílias misturam-se: latent diffusion é diffusion dentro do espaço comprimido de um VAE. Para
integrar um modelo pronto, a família conta pouco; contam qualidade, licença, custo e controlo
**[+]**.

## 4 · Fine-tuning e treino

Só depois de falharem o pedido e as imagens de referência.

- **Dados:** pares imagem e legenda limpos. Tirar imagens pequenas, duplicadas (são decoradas),
  impróprias ou feias. Legendas descritivas e verdadeiras: reescrever as fracas, remover as
  erradas. O modelo imita o nível do que vê.
- **Recorte:** se cortar algo que a legenda descreve, o par deixa de coincidir.
- **Datasets públicos** (ex.: LAION) trazem links para imagens que podem ter direitos de autor.
  Usar só versões revistas.
- **Para um estilo ou produto**, LoRA sobre um modelo aberto costuma chegar **[+]**. A lógica é a
  de `llm-adaptation-detail.md` §5.
- **Construir um modelo** tem cinco fases: dados, arquitectura (U-Net ou Diffusion Transformer),
  treino, geração, avaliação. Fora do âmbito de quase todos os projectos.

## 5 · Vídeo

- **Porque custa tanto:** 5 segundos a 24 fps em 720p são 120 imagens que têm de bater certo entre
  si. Os modelos geram pequeno, em espaço comprimido, e aumentam a resolução e os frames no fim.
- **O que falha:** coerência temporal (objectos que mudam a meio), várias acções no mesmo clip,
  mãos e contactos.
- **Peças longas:** juntar clips curtos, com a última imagem de um a servir de início do seguinte,
  e montar fora do modelo **[+]**.
- **Som, legendas e texto:** acrescentar na montagem, onde são exactos **[+]**.

## 6 · Métricas

| Métrica | Mede | Melhor | Não vê |
|---|---|---|---|
| Inception Score | Qualidade e diversidade | Maior | Repetição dentro de cada categoria |
| FID | Distância às imagens reais | Menor | Pode discordar das pessoas; pede 10 000 ou mais imagens |
| CLIP | Se a imagem corresponde ao texto | Maior | Contagens |
| FVD | Como o FID, para vídeo | Menor | — |

Só comparar valores calculados da mesma maneira. Num produto, contam mais: taxa de
aproveitamento, correcções por peça, custo e tempo por peça publicada **[+]**.

**Verificação automática do resultado [+]:** OCR para confirmar o texto; um modelo com visão para
contar objectos ou procurar o que é proibido; dimensões e formato por código. É o verificador de
`llm-reasoning.md` §3: gerar, verificar, repetir até k vezes, e depois uma pessoa.

## 7 · Contas

`custo por peça = custo por geração × gerações por peça aproveitada + revisão humana` **[+]**

- API: preço por imagem ou por segundo de vídeo, conforme qualidade e tamanho.
- Modelo próprio: tempo por geração × custo da GPU, contando as horas paradas **[+]**.
- Vídeo: juntar as imagens iniciais rejeitadas, que são baratas, e os clips rejeitados, que não são.
- Guardar os ficheiros também custa: definir por quanto tempo **[+]**.

## 8 · Diagnóstico rápido

| Sintoma | Ver primeiro |
|---|---|
| Texto com erros | Entre aspas e mais curto; senão, compor por código |
| Número errado de objectos | Gerar várias e verificar; compor |
| A personagem ou o produto muda | Imagens de referência; depois fine-tuning |
| A edição altera o resto | Uma alteração por ronda; repetir o que fica igual; editar só a zona |
| Imagem estragada ou saturada | Guidance alta de mais |
| Não dá para repetir um resultado | Seed, modelo e versão não foram guardados |
| Ignora parte do pedido | Pedido longo ou cortado; confirmar o que chegou ao modelo |
| Vídeo incoerente | Uma só acção, clip mais curto, partir de uma imagem |
