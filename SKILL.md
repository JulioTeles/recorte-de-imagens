---
name: figma-smart-crop
description: >-
  Corta uma ou mais imagens selecionadas no Figma em três proporções específicas
  (1280x720 para 16:9, 540x810 para 6:9 e 360x540 para 2:3), identificando
  visualmente a parte mais relevante de cada foto, e exporta os resultados em JPG
  em uma mesma página.
---

# Figma Smart Crop (3 Proporções + Exportação JPG)

Esta skill orienta o agente a pegar uma ou mais imagens selecionadas no Figma, identificar visualmente a região mais relevante de cada foto, gerar os 3 cortes obrigatórios preservando o ponto focal e exportar tudo em JPG na mesma página.

## Regras de Corte

Para **cada** imagem selecionada, gere exatamente **3 cortes** com as dimensões e proporções abaixo:

1. **16:9** → `1280 × 720` pixels
2. **6:9** → `540 × 810` pixels
3. **2:3** → `360 × 540` pixels

## Passo a Passo

0. **Perguntar quais tamanhos gerar**: antes de iniciar os cortes, pergunte ao usuário se deseja gerar todos os tamanhos ou apenas um específico:
   - **[1]** Cortar todos os tamanhos (`16:9`, `6:9` e `2:3`)
   - **[2]** Cortar apenas **16:9** (`1280 × 720 px` — paisagem)
   - **[3]** Cortar apenas **6:9** (`540 × 810 px` — vertical)
   - **[4]** Cortar apenas **2:3** (`360 × 540 px` — retrato)
1. **Verificar a seleção no Figma**: inspecione `figma.currentPage.selection` e identifique todos os nós com preenchimento do tipo `IMAGE`.
2. **Identificar a parte mais relevante de cada foto**: analise visualmente cada imagem para determinar o ponto focal `(fx, fy)` mais relevante (rostos, pessoas, produto ou elemento principal).
3. **Criar os 3 cortes na mesma página**: crie os 3 frames (`1280×720`, `540×810`, `360×540`) aplicando `scaleMode: "CROP"` com `imageTransform` centralizado no ponto focal `(fx, fy)`.
5. **Exportação em JPG com links individuais**:
    - Configure cada recorte para exportação em JPG, na escala 1x.
    - **Qualidade e limite de 300 KB (sem alterar dimensões):**
      - Como a API nativa do Figma (`exportAsync({ format: "JPG" })`) não possui parâmetro de qualidade, **comprima os bytes do JPG após a exportação** usando `<canvas>` (`canvas.toBlob(..., "image/jpeg", quality)`) ou script local mantendo exatamente as mesmas dimensões em pixels.
      - Se a imagem for **maior que 300 KB**, utilize compressão JPEG com qualidade de **88/100** (`0.88`), ajustando gradualmente apenas se ainda ultrapassar 300 KB.
      - Se ficar consideravelmente abaixo de 300 KB, **aumente a qualidade** o máximo possível para aproveitar melhor o limite disponível de 300 KB para a LP.
      - **NUNCA altere as dimensões em pixels** (`1280×720`, `540×810` ou `360×540`).
    - Exporte cada recorte pelo Figma e obtenha seu link de download.
    - Entregue um link individual para cada recorte — não apenas
   um link para a imagem original.
    - Organize os resultados em uma tabela com:
   nome da imagem, dimensões, tamanho em KB e link para baixar.
    - Use exclusivamente os links retornados pelo Figma. Nunca apresente endereços locais ou internos como links de download.
    - Não crie ZIP nem montagem com todas as imagens.
    - Informe que os links são temporários e recomende baixar em seguida.
    - Confira o tamanho de cada JPG. Se ultrapassar 300 KB,
   informe isso claramente; não afirme que o limite foi atendido.
