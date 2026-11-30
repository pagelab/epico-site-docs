---
title: Defina a identidade do site para os buscadores
description: Como operar a aba SEO do painel Épico Site, com a identidade, o negócio local, o modelo do título e a imagem padrão, a página inicial e a aparência na busca de cada post, página, categoria e tag.
topic: painel-epico-site
draft: false
lastReviewed: 2026-11-30
keywords:
  - "SEO"
  - "Google"
  - "buscadores"
  - "search engines"
  - "dados estruturados"
  - "structured data"
  - "schema"
  - "schema.org"
  - "JSON-LD"
  - "rich results"
  - "resultados avançados"
  - "Knowledge Graph"
  - "painel de conhecimento"
  - "Organization"
  - "organização"
  - "empresa"
  - "marca"
  - "Person"
  - "pessoa"
  - "site pessoal"
  - "sameAs"
  - "redes sociais"
  - "perfis oficiais"
  - "Instagram"
  - "LinkedIn"
  - "perfil do usuário"
  - "foto do perfil"
  - "avatar"
  - "Gravatar"
  - "identidade do site"
  - "negócio local"
  - "LocalBusiness"
  - "horário de funcionamento"
  - "título SEO"
  - "meta description"
  - "imagem de compartilhamento"
  - "noindex"
  - "aparência na busca"
sidebar:
  order: 4.5
---

A aba **SEO** diz aos buscadores quem está por trás do site. Com ela, o site
publicado passa a informar ao Google se é uma organização ou uma pessoa, o
nome público, o logotipo e os perfis oficiais nas redes sociais. Essas
informações saem como dados estruturados, um formato que os buscadores leem e
os visitantes não veem.

A aba também define como o título de cada página aparece na aba do navegador
e nos resultados de busca, a imagem usada quando um link do site é
compartilhado e os textos da página inicial. O ajuste fino de cada post,
página, categoria e tag fica no próprio conteúdo, como mostra a seção
[Aparência na busca de cada conteúdo](#aparência-na-busca-de-cada-conteúdo).

Abra **Épico Site → Configurações** e escolha a aba **SEO**, logo abaixo de
**Recursos**. Ela tem as seções **Identidade**, **Negócio local**, **Padrões
do site** e **Página inicial**.

## O que o site publica sem configurar nada

Mesmo com a aba vazia, o site publicado já descreve a si mesmo para os
buscadores. A página inicial informa o próprio site, com nome e endereço, e
cada artigo informa título, datas, autor e a trilha de navegação. A seção
Identidade acrescenta quem responde pelo site e liga os artigos a essa
identidade como responsável pela publicação.

## Identidade

### Identidade do site

O campo **Identidade do site** escolhe o tipo de identidade:

- **Não definida (só o WebSite)** é o padrão. O site publica apenas os dados
  do próprio site, sem dizer quem está por trás dele.
- **Organização** serve para empresa, marca ou projeto.
- **Negócio local** serve para loja, consultório, escritório ou outro
  negócio com endereço que atende o público. Ele publica tudo o que a
  Organização publica e libera a seção
  [Negócio local](#negócio-local).
- **Pessoa** serve para um site pessoal.

O tipo nunca é adivinhado a partir do conteúdo. Ele só existe quando você o
escolhe aqui.

### Nome público

Aparece depois que um tipo é escolhido. É o nome mostrado aos buscadores
quando ele for diferente do título do site, definido em **Configurações →
Geral** do WordPress. Deixe vazio para usar o título do site.

Uma **Organização** ou um **Negócio local** também publica o logotipo
escolhido em **Logotipo**, na aba Identidade visual. Veja
[Identidade e comportamento](/painel-epico-site/identidade-visual/#identidade-e-comportamento).

### Perfil do usuário

O campo **Perfil do usuário** escolhe o usuário do WordPress cujas redes
sociais e foto representam o site. A lista mostra os usuários que podem
editar posts.

- Sem escolha, vale o **Administrador principal** do site, indicado na
  primeira opção da lista.
- **Ninguém** não publica perfil nenhum.

As redes desse usuário são publicadas como os perfis oficiais da identidade
escolhida acima. Elas também alimentam o item **Redes sociais** da página de
contato. Escolha um usuário que represente o site ou a marca. Para uma
organização, pode valer a pena criar um usuário só para isso, com as redes da
marca.

E-mail, telefone e endereço nunca são publicados por esta seção.

### Foto do perfil

Logo abaixo do seletor, o campo **Foto do perfil** mostra a foto do usuário
escolhido. É a mesma foto do campo **Foto do perfil** em **Usuários →
Perfil**: trocar aqui troca lá também. Envie uma imagem quadrada, com pelo
menos 192 pixels de lado.

A foto substitui a imagem padrão do WordPress, que vem do Gravatar, em todo o
site, inclusive na caixa do autor. Assim você não precisa criar conta em
outro serviço. Sem foto, o WordPress continua usando a imagem padrão. Se você acabou de trocar o usuário no seletor, salve as
configurações antes de editar a foto.

## Negócio local

A seção aparece só quando **Negócio local** está escolhido em **Identidade do
site**. Os dados vão apenas para os buscadores, que podem mostrá-los nos
resultados e nos mapas. Nada aqui muda a página de contato, que tem os
próprios campos em
[Página de contato](/painel-epico-site/recursos-do-site/#página-de-contato).
Todos os campos são opcionais.

- **Telefone** recebe o número com o DDD, como +55 11 4000-0000.
- **Endereço** recebe rua, número e complemento, do jeito que o cliente
  escreveria. **Cidade**, **Estado ou região** e **CEP** completam o
  endereço.
- **Código do país** recebe as duas letras do país, como BR para o Brasil ou
  PT para Portugal.
- **Horário de funcionamento** reúne blocos de horário. Cada bloco é um
  grupo de **Dias** com o mesmo horário, com **Abre** e **Fecha** em passos de
  15 minutos. Cada bloco novo começa com 9h às 18h. Use **Adicionar horário**
  para os dias com outro horário, como o sábado. Dias sem bloco não aparecem
  na lista publicada.

O site confere cada dado antes de publicar. Um telefone com menos de sete
dígitos ou um país que não tenha duas letras fica de fora, e o restante segue
publicado.

## Padrões do site

- **Separador do título** é o caractere entre o título da página e o nome do
  site, na aba do navegador e nos resultados de busca. O padrão é o
  **Hífen**. As outras opções são **Barra vertical**, **Ponto médio**,
  **Marcador**, **Aspas angulares** e **Til**, cada uma com um exemplo no
  próprio seletor.
- **Ordem do título** escolhe entre **Título da página, depois o nome do
  site**, o padrão, e **Nome do site, depois o título da página**.
- **Imagem padrão de compartilhamento** é a imagem mostrada quando um link do
  site é compartilhado e a página não tem imagem de compartilhamento própria
  nem imagem destacada. Use uma imagem de pelo menos 1200 por 630 pixels.

O separador e a ordem valem também para as páginas cujo título você escreveu
no próprio conteúdo.

## Página inicial

Os dois campos valem quando a página inicial do site lista os últimos posts,
como definido em **Configurações → Leitura → Seus posts mais recentes** do
WordPress. Se a inicial for uma página fixa, edite o título e a descrição na
aparência na busca da própria página.

- **Título da inicial** é o título mostrado nos resultados de busca. Vazio
  usa o nome do site.
- **Descrição da inicial** é o resumo mostrado abaixo do título. Vazio usa o
  slogan do site, definido em **Configurações → Geral** do WordPress.

## Aparência na busca de cada conteúdo

Cada post e cada página pode ter título, descrição e imagem próprios para os
buscadores e para o compartilhamento. No editor, abra o menu **Épico Site**
na lateral e procure a seção **Aparência na busca**:

- **Título da página** é o título mostrado nos resultados de busca e na aba
  do navegador. O nome do site entra depois dele, conforme os padrões acima.
  Vazio usa o título do conteúdo. Cabem cerca de 60 caracteres.
- **Descrição** é o resumo mostrado abaixo do título nos resultados e quando
  o link é compartilhado. Vazio usa o primeiro parágrafo. Cabem cerca de 155
  caracteres.
- **Imagem de compartilhamento** é a imagem mostrada quando o conteúdo é
  compartilhado nas redes sociais. Vazio usa a imagem destacada e, sem ela, a
  imagem padrão da aba SEO.
- **Buscadores** escolhe entre **Mostrar nos resultados de busca**, o padrão,
  e **Ocultar dos resultados de busca**. Ocultar tira o conteúdo do Google,
  do sitemap, da busca deste site e da versão em Markdown. Ele continua
  publicado, e quem tiver o link ainda consegue abrir.

A seção mostra uma **Prévia do resultado de busca** com contadores de
caracteres, para você ajustar os textos antes de publicar. O que você
escrever aqui vale mais que o texto tirado do conteúdo e que um plugin de SEO
instalado. Campo vazio deixa valer a fonte seguinte.

### Categorias e tags

O arquivo de uma categoria ou de uma tag também tem aparência na busca. Em
**Posts → Categorias** ou **Posts → Tags**, crie ou edite o item e preencha a
seção **Aparência na busca**, com **Título da página**, **Descrição** e
**Buscadores**. Vazios, o título usa o nome do item e a descrição usa a
descrição dele. Ocultar tira o arquivo do Google e do sitemap. O arquivo não
tem imagem de compartilhamento própria.

## Cadastre as redes sociais no perfil do usuário

As redes ficam no perfil do usuário escolhido, não no painel:

1. No WordPress, abra **Usuários** e edite o usuário escolhido. Se for o seu
   próprio usuário, abra **Usuários → Perfil**.
2. Na seção **Redes sociais (Épico Site)**, adicione uma linha por rede.
3. Em **Rede**, escolha Instagram, Facebook, LinkedIn, X, YouTube, TikTok,
   Threads, Pinterest ou GitHub.
4. Em **Endereço do perfil**, cole o endereço completo, começando com
   `https`.
5. Clique em **Atualizar perfil**.

Endereços que não pertencem à rede escolhida são descartados, assim como
endereços sem `https`. Endereços repetidos entram uma vez só, até um total de
dez perfis.

As mesmas redes aparecem na caixa do autor, no fim dos artigos desse usuário.
Se o perfil já tiver redes preenchidas pelo plugin de SEO, elas são usadas
como reserva, e o que estiver na lista do Épico Site vale mais.

## Confira o resultado

1. Salve a aba SEO e aguarde a publicação indicada na barra superior do
   WordPress.
2. Abra o [validador de dados estruturados do Schema.org](https://validator.schema.org/)
   e informe o endereço da página inicial do site publicado.
3. Confira se a identidade aparece com o tipo, o nome e os perfis esperados.
   Num negócio local, confira também o endereço, o telefone e o horário.
   Repita o teste com o endereço de um artigo, que deve trazer a identidade
   como responsável pela publicação.

Os buscadores leem essas informações na próxima visita ao site. O Google
decide se e quando as usa nos resultados, e a mudança pode levar dias ou
semanas para aparecer.

Se preferir contratar a execução, fale com a equipe Épico pelos canais de
suporte da sua área de cliente.

## Relacionados

- [Conheça o painel Épico Site](/painel-epico-site/)
- [Aplique a identidade visual do site](/painel-epico-site/identidade-visual/)
- [Ative e desative recursos do site](/painel-epico-site/recursos-do-site/#página-de-contato)
- [Gerencie dados, segurança e backup do plugin](/painel-epico-site/gerenciamento/#ocultar-o-site-publicado-dos-buscadores)
