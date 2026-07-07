# Upsell 2 TSL — Plano Nutrição Ativadora

Página de vendas (Text Sales Letter) gerada a partir do roteiro de VSL
`Upsell 2 - Plano Nutrição Ativadora` (v5), usando a **estrutura invisível da
TSL campeã do Upsell 1** (`upsell-tsl-musa-elite/index.html`, que bateu o controle).

Mesmo DNA do funil (Inter, coluna 640px, mobile-first, CTA verde), com pele
nova pra dar sensação de página diferente: **verde-esmeralda + âmbar** no lugar
do rosa, títulos em **Manrope**, barra de alerta **laranja**.

## Arquivos
- `index.html` — a página completa (21 seções)
- `styles.css` — design system adaptado + componentes novos (comparação de
  alunas, card de estudo, card do nutricionista, DM do Instagram, timeline 30/60/90)
- `script.js` — ano dinâmico do rodapé
- `assets/` — imagens

## ⚠️ O QUE TROCAR ANTES DE PUBLICAR

### 1. Links de checkout (3 botões de compra)
Procure por `<!-- TROCAR pelo link de checkout` no `index.html`.
Os 3 botões `.cta-btn` estão com `href="#"`. Troque pelo link de **aceite do upsell 2**.

### 2. Link de recusa (2 links "Não, obrigada")
Procure por `<!-- TROCAR pela URL de recusa`.
Estão com `href="#"`. Aponte pra próxima etapa do funil (página de obrigado/acesso ou downsell).

### 3. Fotos das alunas (placeholders — bloco 5 do roteiro)
Coloque os arquivos em `assets/` com estes nomes (a página troca sozinha):
- `larissa-antes.jpg` / `larissa-depois.jpg` — antes/depois da Larissa (resultado bom, sem plano alimentar)
- `tatiane-antes.jpg` / `tatiane-depois.jpg` — antes/depois da Tatiane (resultado forte, com plano alimentar)

> Instrução do roteiro: fotos naturais, transformação possível e crível
> (nada exagerado), mas visualmente bonita. Formato retrato 3:4.

- `tatiane-noronha.jpg` — foto da Tatiane em Fernando de Noronha, **formato 9:16**
  (aparece com legenda de local + autorização de uso de imagem)

### 3b. Carrossel Murilo + Tiago (card do nutricionista)
- `murilo-tiago-1.jpg` / `murilo-tiago-2.jpg` / `murilo-tiago-3.jpg` — fotos dos
  dois juntos, formato retrato 4:5. Carrossel de arrastar (scroll-snap, sem JS).
  Dá pra adicionar/remover slides duplicando o `<div class="carousel-slide">`.

### 4. Foto do nutricionista
- `tiago.jpg` — foto do Tiago Gimenez (hoje mostra círculo verde com "T").
  Instagram dele: https://www.instagram.com/tiagonutrainer

### 4b. Imagens do produto (placeholders tracejados na página)
- `nutricao-ativadora-logo.png` — logo do plano (bloco verde de apresentação do produto)
- `guia-suplementacao-mockup.png` — mockup do bônus Guia de Suplementação Natural
- `produto-experts.png` — imagem do produto + Murilo e Tiago (dentro do box de preço)

### 5. Print do direct (bloco 16)
O print do Instagram é **simulado em HTML/CSS** (`.ig-dm`), já sem @ visível,
conforme o roteiro pede. Se preferir usar uma imagem real, substitua o bloco
`<div class="ig-dm">` por um `<img>` — mas tampe o @ da usuária.

### 6. Páginas legais
O rodapé linka `privacidade.html`, `termos.html`, `contato.html` — criar ou ajustar.

## Preço configurado (versão preço 1)
**12x de R$ 25 / R$ 247 à vista.**
(Âncoras: consulta R$ 4.000–5.000/ano no texto e preço cheio R$ 990 na escassez.)
Para mudar pro preço 2 do roteiro (12x R$ 41 / R$ 397), edite o bloco `.price-callout`
e a seção `.scarcity`.

## Deploy
É só HTML/CSS/JS estático. Suba a pasta inteira em qualquer host estático
(Vercel, Netlify, etc.) ou no builder do funil.

## Pré-visualizar PDF
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome --headless --print-to-pdf=out.pdf --no-pdf-header-footer index.html`
