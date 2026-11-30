---
title: Opere o seu site no dia a dia
description: Como o WordPress e o site publicado na Cloudflare trabalham juntos, quanto tempo a publicação leva, o que o plugin Épico Site oferece e o que dá para publicar nos posts.
topic: primeiros-passos
draft: false
lastReviewed: 2026-11-30
keywords:
  - "dia a dia"
  - "rotina"
  - "operação do site"
  - "guia rápido"
  - "visão geral"
  - "quanto tempo demora"
  - "demora para aparecer"
  - "alteração não aparece"
  - "não atualizou"
  - "instalar plugin"
  - "plugin não funciona"
  - "blocos permitidos"
  - "blocos do editor"
  - "o que posso publicar"
  - "daily use"
  - "uso diario"
sidebar:
  order: 3
---

Este guia resume a rotina de quem cuida de um site com o kit do Épico Site,
entregue no Site Horizonte e no Site Fronteira. Ele explica onde você
trabalha, quando as mudanças aparecem para o visitante e quais são os
limites do que o site publica. Os detalhes de cada opção ficam nos tutoriais
indicados ao longo do texto.

## Como o seu site funciona

O seu site tem duas partes que trabalham juntas:

- **O WordPress fica nos bastidores.** É onde você escreve os posts, monta
  as páginas, troca imagens e ajusta as configurações. Só você e a sua
  equipe acessam essa parte.
- **O site que o visitante vê é estático e mora na Cloudflare.** A partir do
  conteúdo do WordPress, o sistema gera uma versão pronta de cada página e a
  publica na rede da Cloudflare. O visitante nunca chega ao WordPress, o que
  deixa o site mais rápido e reduz a exposição do painel.

Esse modelo se chama headless. Na prática, ele muda duas coisas na sua
rotina: as alterações levam alguns minutos para aparecer, e o site publica
apenas o que o sistema sabe transformar em página estática. As próximas
seções tratam desses dois pontos.

## A publicação leva alguns minutos

Toda vez que você salva o painel Épico Site ou publica e atualiza um
conteúdo, o WordPress pede à Cloudflare uma nova publicação do site. O
sistema gera de novo as páginas e só então troca a versão no ar. Esse
processo leva alguns minutos.

Enquanto isso:

- **O site continua no ar com a versão anterior.** O visitante não vê uma
  página quebrada nem um site fora do ar durante a troca.
- **O indicador de publicação mostra o andamento.** Ele aparece na barra
  superior do WordPress, com frases como "Publicando suas alterações" e
  "Site atualizado", e também no editor de conteúdo.
- **Espere a publicação terminar antes de conferir.** Se a alteração ainda
  não apareceu, confira o indicador, aguarde a confirmação e recarregue a
  página no navegador.

Se um pedido de publicação falhar, o painel tenta de novo sozinho e avisa na
barra do WordPress. Para entender o que entra em cada publicação e onde ver
o histórico, veja
[Controle o que o site publica](/painel-epico-site/publicacao-do-site/).

## O que o plugin Épico Site oferece

Tudo o que é próprio do Épico Site fica no menu **Épico Site** da barra
lateral do WordPress, marcado com o ícone de foguete:

- **Configurações** é o painel do site, com abas para identidade visual,
  publicação, blog, recursos, SEO, geração de leads, integrações,
  privacidade, código extra, gerenciamento e suporte.
- **Cabeçalho e rodapé** monta a estrutura, o menu, os botões e o logo
  dessas partes e decide em quais páginas cada uma aparece. Veja
  [Monte o cabeçalho e o rodapé do site](/painel-epico-site/cabecalho-e-rodape/).
- **Ofertas** guarda chamadas reutilizáveis para um produto, serviço ou
  material, com título, descrição, imagem e até dois botões. Você edita a
  oferta uma vez e todo post que a exibe muda junto. Veja
  [Crie ofertas e mostre nos posts](/painel-epico-site/ofertas/).
- **Todos os leads** reúne os contatos capturados pelos formulários, pelo
  pop-up e pelo chat, com exportação. Veja
  [Acompanhe e exporte os seus leads](/painel-epico-site/gerencie-os-leads/).
- **Todas as iscas** guarda os materiais entregues em troca do contato,
  como e-books e checklists. Veja
  [Entregue iscas e notifique novos leads](/painel-epico-site/iscas-e-notificacoes/).
- **Licença** ativa a chave que libera as atualizações do plugin e do tema.
  Veja [Use o suporte e ative a licença do plugin](/painel-epico-site/suporte-e-licenca/).

## Painel global e ajustes em cada conteúdo

O painel em **Épico Site → Configurações** define o padrão do site inteiro.
Cada aba tem um tutorial próprio, com o que cada opção faz e o valor padrão.
Comece por [Conheça o painel Épico Site](/painel-epico-site/), que explica
as seções e o atalho de busca do painel.

Várias dessas opções podem ser sobrescritas no próprio editor do WordPress,
para um post ou uma página específicos. Na lateral do editor:

- **No menu Épico Site**, vários recursos do artigo oferecem **Padrão do
  painel**, **Ativado** e **Desativado**. Ativado ou Desativado vale só para
  aquele conteúdo. Veja
  [Ative e desative recursos do site](/painel-epico-site/recursos-do-site/).
- **Código extra** recebe CSS e JavaScript que valem só para aquele
  endereço. Veja
  [Adicione código personalizado ao site](/painel-epico-site/codigo-extra/).
- **Aparência na busca** define o título, a descrição e a imagem daquele
  conteúdo nos buscadores e no compartilhamento, e pode ocultá-lo do Google.
  Veja
  [Aparência na busca de cada conteúdo](/painel-epico-site/seo-do-site/#aparência-na-busca-de-cada-conteúdo).
- **Comentários** seguem a decisão de discussão de cada post, como no
  WordPress de sempre.

Quando um conteúdo não tem ajuste próprio, ele segue o painel. Assim você
muda o site todo num lugar só e trata as exceções onde elas acontecem.

## Plugins no WordPress

A grande maioria dos plugins de WordPress não funciona neste modelo. O
motivo é simples: o visitante não passa pelo WordPress, então o que um
plugin faria na hora da visita não acontece no site publicado.

Isso vale especialmente para os plugins que alteram a frente do site, como
construtores de páginas, sliders, formulários, pop-ups, galerias, botões de
chat, cache e otimização. Instalados, eles podem até aparecer no WordPress,
mas não chegam à página que o visitante vê. Alguns ainda deixam o painel
mais lento ou entram em conflito com o kit.

Por isso, ao abrir **Plugins → Adicionar plugin**, o WordPress mostra antes
um aviso que explica essa limitação. O botão **Quero instalar plugins mesmo
assim** libera a tela durante a sessão do navegador. A instalação continua
permitida, e o aviso serve só para a decisão ser consciente.

O kit já cobre as funções mais comuns de um site de conteúdo, como captura
de leads, pop-up, chat, consentimento, compartilhamento, SEO e integrações
de e-mail marketing e análise. Antes de instalar um plugin para uma dessas
funções, confira se o painel já resolve.

Se precisar de alguma funcionalidade que o site ainda não oferece, entre em
contato com o suporte pela Área de Clientes em
[app.epico.site](https://app.epico.site). A equipe Épico avalia o pedido e
indica o caminho, seja um recurso do painel, uma integração externa ou um
orçamento.

## O que dá para publicar nos posts

O editor de blocos do WordPress mostra apenas uma parte dos blocos que você
encontraria numa instalação comum. A lógica é a mesma dos plugins: cada
bloco precisa ter uma versão estática equivalente no site publicado. Por
isso o editor oferece só os blocos que o sistema sabe reproduzir com
fidelidade, e o que você monta no editor é o que o visitante vê.

Nos posts, você conta com:

- **Texto:** parágrafo, título, lista, citação, tabela e código.
- **Mídia:** imagem, galeria, vídeo, áudio e arquivo para download.
- **Incorporações** de provedores conhecidos, como vídeos do YouTube e do
  Vimeo. A aba Privacidade pode exigir o consentimento do visitante antes
  de carregá-las.
- **Apresentação:** abas, botões, colunas, grupo, separador e espaçador. O
  grupo cria uma caixa com fundo e aceita parágrafo, título, imagem e lista.
- **Caixa flutuante:** uma caixa com imagem, título e lista que fica ao lado
  do texto, à esquerda ou à direita. Procure **Caixa flutuante (esquerda)**
  ou **Caixa flutuante (direita)** no inseridor de blocos. Veja
  [Destaque informações com a caixa flutuante](/editar-seu-site/caixa-flutuante/).
- **Oferta:** o bloco **Oferta** exibe uma das ofertas publicadas no menu
  **Épico Site → Ofertas**. Escolha a oferta na lateral do editor. O
  conteúdo dela é editado no próprio registro da oferta, e não no post. Veja
  [Crie ofertas e mostre nos posts](/painel-epico-site/ofertas/).
- **Blocos de post:** Autoria, Breadcrumbs, Post Meta, Redes Sociais e
  Tópicos. Eles vêm desligados e são ativados na sub-aba **Módulos** da aba
  Recursos.

Ficam de fora os blocos que dependem do WordPress na hora da visita ou que
não têm versão estática fiel. É o caso de shortcodes, widgets e blocos
criados por outros plugins, como formulários e lojas. Se um conteúdo antigo
tiver um desses elementos, ele não aparece no site publicado. Para capturar
contatos, use os recursos da aba Geração de leads, descritos em
[Capture leads no conteúdo, no pop-up e no chat](/painel-epico-site/captura-de-leads/).

## Fazer por conta própria ou com a equipe Épico

Os tutoriais deste acervo cobrem cada passo da operação, e você pode seguir
por conta própria. Se preferir que a equipe Épico execute configurações,
páginas ou conteúdo, os serviços adicionais estão na Área de Clientes, e a
contratação é opcional.
