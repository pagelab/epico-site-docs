---
title: Controle o que o site publica
description: Como operar a aba Publicação do painel Épico Site, com endereço público, política de publicação, listas de conteúdo e o estado da publicação.
topic: painel-epico-site
draft: false
lastReviewed: 2026-11-30
keywords:
  - "publicação"
  - "publish"
  - "publicar alterações"
  - "endereço público"
  - "URL do site"
  - "estado da publicação"
  - "status da publicação"
  - "não atualizou"
  - "alteração não aparece"
  - "site não atualiza"
  - "Cloudflare"
  - "rebuild"
  - "deploy"
  - "o que vai para o site"
  - "política de publicação"
sidebar:
  order: 3
---

A aba **Publicação** decide qual conteúdo do WordPress chega ao site
publicado e mostra se as suas alterações já estão no ar. O site publicado é
gerado a partir do conteúdo do WordPress, e esta aba é o controle do que
entra nessa geração.

Abra **Épico Site → Configurações** e escolha a aba **Publicação**.

## Endereço público do site

O campo **Endereço público do site (origem)** informa o endereço que os
visitantes acessam, como o domínio próprio do site. Não é o endereço do
WordPress. Ele alimenta o link **Ver no site** e os links **Ver** do editor,
da barra superior e das listas de posts e páginas. Também restringe quais origens
podem enviar o formulário de captura de leads. Os links públicos preservam o
endereço de cada conteúdo, e as prévias continuam sendo do WordPress.

Enquanto estiver vazio, os formulários aceitam envios de qualquer origem e o
link **Ver no site** não aparece. Preencha com o endereço completo, começando
com `https://`.

## Política de publicação

A **Política de publicação** controla para quais páginas e posts o site final
gera endereços:

| Opção | O que publica |
| --- | --- |
| Não publicar nada | Nada é publicado. É o padrão de fábrica |
| Publicar todas as páginas e posts | Todo conteúdo publicado no WordPress |
| Publicar somente as páginas | Apenas páginas publicadas |
| Publicar somente os posts | Apenas posts publicados |
| Publicar somente o conteúdo selecionado | Apenas o conteúdo da lista de inclusão |
| Publicar tudo, exceto o conteúdo selecionado | Todo o conteúdo, menos o da lista de exclusão |

A escolha das duas últimas opções revela a lista logo abaixo da política.
Comece a digitar um título para filtrar e selecione os itens. Cada item
mostra se é página ou post. Somente conteúdo com estado publicado entra no
site, e a política nunca muda o funcionamento do próprio WordPress.

Duas regras especiais protegem o site:

- Quando a página inicial é uma página fixa, ela é sempre publicada, mesmo se
  estiver na lista de exclusão.
- Se a sua escolha deixar o site vazio ou sem página inicial, a publicação é
  recusada e o site que está no ar continua como está. O painel avisa com
  mensagens explicando a causa antes de você salvar.

## Resultado por conteúdo

No editor de cada página ou post, a caixa **Publicação do site** mostra o
resultado efetivo daquele conteúdo: se entra no site, se fica de fora e por
quê. Com o endereço público preenchido, a caixa também traz o link
**Ver no site** para conferir a página publicada.

## Verificações de publicação

Antes de cada publicação, o painel confere os pontos que mais costumam
impedir o site de ser atualizado. O resultado fica no card **Verificações**,
na aba Publicação, logo acima do estado da publicação. Cada item traz um
selo e, quando dá para resolver no painel, um botão que leva ao lugar certo.

- **Impede a publicação** marca um problema que faria a publicação falhar.
  Enquanto ele existir, o painel nem inicia a publicação, para não gastar uma
  tentativa à toa. É o caso de um cabeçalho ou rodapé com erro, resolvido
  abrindo a parte em **Cabeçalho e rodapé** e salvando de novo.
- **Aviso** marca algo que não impede a publicação, mas muda o resultado.
  Por exemplo, um ícone do site que não serve e sai do site até ser trocado,
  uma oferta publicada que está incompleta e não aparece, ou o endereço
  público ainda vazio.

Em sites na Hostinger, o card também avisa quando a CDN da Hostinger, na
frente do WordPress, pode barrar a publicação. A orientação é desativar essa
CDN no painel da Hostinger, já que o site público é servido pela Cloudflare,
ou baixar o nível de segurança dela para Low.

Quando uma publicação não começa por causa de uma verificação, o editor de
conteúdo mostra o primeiro motivo e o botão **Ver verificações**.

## Estado da publicação

Cada salvamento de conteúdo ou de configuração pede uma nova publicação do
site. Você acompanha o andamento em três lugares:

- Na **barra superior do WordPress**, o indicador de estado da publicação
  mostra frases como "Publicando suas alterações", "Site atualizado" ou
  "Não foi possível atualizar o site". Clicar nele abre a aba Publicação.
- No **editor de conteúdo**, um aviso informa quando o site está sendo
  atualizado e confirma quando as alterações estão no ar.
- No fim da aba **Publicação**, a seção **Registros de publicação** traz a
  frase de apoio e a tabela **Publicações recentes**, com data, desfecho e
  duração de cada publicação.

Se um pedido de publicação falhar, o painel tenta de novo sozinho até três
vezes e avisa na barra do WordPress. Enquanto a nova versão não termina, o
site continua servindo a versão anterior.

## Dados da Cloudflare

A seção reúne quatro campos técnicos, configurados pela equipe Épico:

- **Endereço de publicação da Cloudflare** é o endereço que recebe o pedido
  de gerar uma nova versão do site.
- **Token de API da Cloudflare** permite consultar o resultado da publicação.
- **ID da conta Cloudflare** identifica a conta consultada.
- **Nome do site na Cloudflare** identifica o site cujo resultado aparece no
  painel.

O endereço de publicação fica oculto para administradores comuns depois de
configurado. Os campos de consulta são reservados a quem opera a
infraestrutura. Sem esse acesso, o painel pode indicar que pediu uma
publicação, mas não confirmar que ela terminou. Para revisá-los, fale com o
suporte.

O endereço de publicação vazio significa que mudanças de conteúdo param de
publicar sozinhas, e o site só muda quando o endereço for configurado de novo.

## Relacionados

- [Publique seu site pela primeira vez](/dominio-e-publicacao/publique-seu-site-pela-primeira-vez/)
- [Conecte seu domínio com segurança](/dominio-e-publicacao/conecte-seu-dominio/)
- [Capture leads no conteúdo, no pop-up e no chat](/painel-epico-site/captura-de-leads/)
