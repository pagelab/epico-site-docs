---
title: Cadastre anúncios no painel
description: Como cadastrar anúncios no menu Épico Site, com banner próprio, link de afiliado ou código de rede de anúncios, e qual tamanho de imagem usar em cada área do site.
topic: painel-epico-site
draft: false
lastReviewed: 2026-12-07
keywords:
  - "anúncios"
  - "anuncio"
  - "novo anúncio"
  - "cadastro de anúncios"
  - "banner"
  - "banner próprio"
  - "imagem do banner"
  - "tamanho do banner"
  - "dimensões do banner"
  - "publicidade"
  - "link de afiliado"
  - "afiliado"
  - "Amazon"
  - "Hotmart"
  - "AdSense"
  - "Google AdSense"
  - "Google Ad Manager"
  - "Taboola"
  - "Outbrain"
  - "MGID"
  - "aguardando homologação"
  - "anúncio pausado"
  - "link patrocinado"
  - "monetização"
sidebar:
  order: 7.6
---

O cadastro de anúncios guarda as peças de publicidade do seu site num só
lugar: banners próprios, links de afiliado e códigos de redes de anúncios.
Cada anúncio é um registro próprio, que você cria uma vez e pode pausar ou
retomar quando quiser.

Nesta versão do plugin você cadastra e prepara os anúncios. A escolha do
local, que associa um anúncio a uma área do blog ou do artigo, chega numa
próxima versão.

## Onde fica o cadastro

1. No WordPress, abra **Épico Site → Anúncios**. A lista mostra todos os
   anúncios cadastrados.
2. Para criar um, clique em **Novo anúncio**.
3. Dê um **título interno** ao anúncio. Esse nome aparece só no painel, para
   você reconhecer o anúncio na lista. O visitante não o vê.
4. Escolha o **tipo** do anúncio e preencha os campos desse tipo, descritos a
   seguir.

Cada anúncio tem também o campo **Pausado**. Um anúncio pausado continua no
cadastro, com tudo o que você preencheu, e sai do site na próxima publicação.
Para trazê-lo de volta, desmarque o campo.

## Tipos de anúncio

### Banner próprio

Use este tipo para uma peça que você mesmo criou, como a divulgação de um
produto, curso ou parceiro.

O campo **Formato**, a prévia da imagem e o campo **Destino** descritos aqui
chegam na próxima versão do plugin. Na versão 2.4.6, o Banner próprio não pede
o formato, e o destino do clique fica no campo **Link**, que aceita só
endereços com `https://`. Vale seguir os tamanhos de
[Imagem do banner](#imagem-do-banner) desde já.

- **Formato** é o tamanho da peça e vem antes da imagem. É obrigatório e
  tem seis opções: Billboard 970 × 250, Large Leaderboard 970 × 90,
  Leaderboard 728 × 90, Large Rectangle 336 × 280, Medium Rectangle 300 × 250
  e Half Page 300 × 600. Passe o mouse no ícone de ajuda (?) ao lado de
  **Formato** para ver qual usar em cada área. Abaixo do campo, o link **Veja
  o guia completo das imagens de anúncio** traz para a seção
  [Imagem do banner](#imagem-do-banner).
- **Imagem** é a peça principal. Ela precisa ter a mesma proporção do
  formato e pelo menos o tamanho dele. Depois de escolher a imagem, o painel
  mostra uma prévia com a largura e a proporção do formato.
- **Imagem para celular** é opcional e só aparece nos formatos largos
  (970 × 250, 970 × 90 e 728 × 90), que não cabem no celular. Ela substitui a
  principal em telas estreitas. Nos retângulos esse campo não existe.
- **Texto alternativo** descreve a imagem para leitores de tela e
  buscadores, com até 160 caracteres.
- **Destino** é para onde o clique leva. Pode ser uma página do próprio
  site, começando com `/`, como `/curso`, ou um endereço completo, começando
  com `https://`. Um endereço com `http://` deixa o anúncio com **Campos a
  corrigir** e fora do site.
- **Link patrocinado** marca o link como patrocinado, como pedem os
  buscadores para links pagos.

### Link de afiliado

Use este tipo para divulgar um produto da **Amazon Brasil** ou da
**Hotmart**. Você cola o link de afiliado e o painel reconhece o programa
pelo próprio link.

- **Título** e **texto** apresentam o produto.
- **Imagem** é opcional.
- **Texto do botão** é o convite ao clique, como "Ver na loja".

### Redes de anúncios

O painel aceita o código oficial de **Google AdSense**, **Google Ad
Manager**, **Taboola**, **Outbrain** e **MGID**.

1. Cole o código oficial que a rede forneceu.
2. O painel reconhece a rede e guarda só os identificadores do anúncio. O
   código colado nunca é salvo.
3. O anúncio fica **aguardando homologação** e ainda não aparece no site.

## Estados na lista

Na lista de anúncios, cada registro mostra o estado:

- **Rascunho** é um anúncio que ainda não foi publicado no cadastro.
- **Ativo** é um anúncio publicado e não pausado.
- **Pausado** é um anúncio guardado que sai do site na próxima publicação.

A lista também mostra a prontidão de cada anúncio:

- **Pronto** quer dizer que o anúncio tem o que precisa.
- **Com pendência** quer dizer que falta algo no cadastro. Abra o anúncio
  para ver o que completar.
- **Aguardando homologação** vale para os anúncios de redes, que ainda não
  aparecem no site.

## Imagem do banner

Use os formatos padrão do mercado, os mesmos do
[guia de tamanhos de anúncios do Google AdSense](https://support.google.com/adsense/answer/6002621).
O formato certo depende da área onde o anúncio vai aparecer.

| Área | Formato recomendado |
| --- | --- |
| Topo e final das páginas do blog | Billboard 970 × 250 px, Large Leaderboard 970 × 90 px ou Leaderboard 728 × 90 px |
| Dentro do artigo, após o cabeçalho, no meio do texto e no fim | Medium Rectangle 300 × 250 px ou Large Rectangle 336 × 280 px |
| Célula da grade de posts | Medium Rectangle 300 × 250 px ou Large Rectangle 336 × 280 px |
| Barra lateral | Half Page 300 × 600 px |
| Imagem para celular, só nos formatos largos | Large Mobile 320 × 100 px ou Mobile 320 × 50 px |

Segundo o Google, o 300 × 250 px funciona bem dentro do texto e no fim do
artigo.

A imagem principal precisa ter a mesma proporção do formato escolhido e pelo
menos o tamanho dele. O dobro deixa a peça nítida em telas de alta densidade.
Para um 300 × 250 px, por exemplo, envie 600 × 500 px. A imagem para celular
segue a mesma regra, com pelo menos 320 × 100 px ou 320 × 50 px.

Se a proporção estiver errada ou a imagem for menor que o formato, o anúncio
fica com **Campos a corrigir** e o painel diz o motivo.

A prévia ajuda a conferir antes de salvar. Depois de escolher a imagem, o
painel mostra a peça inteira numa caixa com a largura e a proporção do
formato, por exemplo 728 × 90. Se aparecerem faixas em volta da imagem, a
proporção está errada e a imagem precisa ser refeita. A imagem para celular
aparece na prévia com 320 px de largura.

Na lista de anúncios, o tamanho aparece ao lado do tipo, por exemplo
**Banner próprio (300 × 250)**.

Dicas para uma boa peça:

- Use JPG, PNG ou WebP.
- Escreva o texto dentro da imagem grande o bastante para ler no celular.
- No texto alternativo, descreva a oferta e o destino do clique, como
  "Curso de fotografia com 20% de desconto na loja parceira".
- Você não precisa escrever "Publicidade" na imagem. O site marca a peça
  como **Publicidade**.

## Próximos passos

Para divulgar um produto dentro de um post, com título, imagem e botões, veja
também [Crie ofertas e mostre nos posts](/painel-epico-site/ofertas/).
