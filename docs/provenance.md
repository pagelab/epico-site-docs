# Mapa de proveniência do corpus

> Registro interno de onde cada artigo do acervo veio e para qual slug canônico
> migrou. Não é conteúdo público. Cada task de migração atualiza as próprias
> linhas e mantém `tests/provenance.test.ts` verde.

## Fonte semente

O corpus semente vive fora deste repositório, no workspace
`Produto/Area-de-clientes`, diretório `docs/knowledge-base/`, versionado no
repositório da Área de Clientes. A coluna de commit registra o último commit
que tocou a fonte no momento da migração. É essa a origem exata contra a qual
a revisão factual de `G-CONTENT` compara o texto migrado.

As migrações aplicam apenas os ajustes que as regras editoriais deste acervo
exigem, como trocar ponto e vírgula, travessão longo ou a palavra "setup" em
texto voltado ao cliente. Nada além disso é reescrito sem registro.

## Migrações e artigos novos

| Fonte em `docs/knowledge-base/` | Commit de referência | Destino canônico | Task | Estado |
| --- | --- | --- | --- | --- |
| `01-entenda-o-novo-formato.md` | `eec17af7d3984c45cf82be8c9fd8a925b3888ab5` | [`primeiros-passos/formatos-de-publicacao`](../src/content/docs/primeiros-passos/formatos-de-publicacao.md) | `DOCS-03A` | migrado em 2026-09-08 |
| `03-edicao-e-personalizacao.md` | `3b1b075a1ce3c22fd8c62cac4e9bd4212e3a18d9` | [`editar-seu-site/edicao-e-personalizacao`](../src/content/docs/editar-seu-site/edicao-e-personalizacao.md) | `DOCS-03A` | migrado em 2026-09-08 |
| `02-precos-e-hospedagem.md` | `e32bc9c9d1bebd1c9c90cbe74838a1c6ed7c19fc` | [`servicos-e-suporte/precos-e-hospedagem`](../src/content/docs/servicos-e-suporte/precos-e-hospedagem.md) | `DOCS-03B` | migrado em 2026-09-08 |
| `04-suporte-e-propriedade.md` | `eec17af7d3984c45cf82be8c9fd8a925b3888ab5` | [`servicos-e-suporte/suporte-e-propriedade`](../src/content/docs/servicos-e-suporte/suporte-e-propriedade.md) | `DOCS-03B` | migrado em 2026-09-08 |
| `FAQ.md` | `e32bc9c9d1bebd1c9c90cbe74838a1c6ed7c19fc` | [`perguntas-frequentes/index`](../src/content/docs/perguntas-frequentes/index.md) | `DOCS-03C` | fundido em 2026-09-08 |
| `FAQ-consolidado.md` | `3b1b075a1ce3c22fd8c62cac4e9bd4212e3a18d9` | [`perguntas-frequentes/index`](../src/content/docs/perguntas-frequentes/index.md) | `DOCS-03C` | migrado em 2026-09-08 |
| (sem origem) | n/a | [`licencas-e-downloads/licencas-e-prazos`](../src/content/docs/licencas-e-downloads/licencas-e-prazos.md) | `DOCS-03D` | conteúdo novo em 2026-09-08 |
| (sem origem) | n/a | [`licencas-e-downloads/baixar-arquivos`](../src/content/docs/licencas-e-downloads/baixar-arquivos.md) | `DOCS-03D` | conteúdo novo em 2026-09-08 |
| (sem origem) | n/a | [`dominio-e-publicacao/publique-seu-site-pela-primeira-vez`](../src/content/docs/dominio-e-publicacao/publique-seu-site-pela-primeira-vez.md) | `DOCS-03E` | conteúdo novo em 2026-09-08 |
| (sem origem) | n/a | [`dominio-e-publicacao/conecte-seu-dominio`](../src/content/docs/dominio-e-publicacao/conecte-seu-dominio.md) | `DOCS-03E` | conteúdo novo em 2026-09-08 |
| (sem origem) | n/a | [`painel-epico-site/index`](../src/content/docs/painel-epico-site/index.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/identidade-visual`](../src/content/docs/painel-epico-site/identidade-visual.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/publicacao-do-site`](../src/content/docs/painel-epico-site/publicacao-do-site.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/recursos-do-site`](../src/content/docs/painel-epico-site/recursos-do-site.md) | `DOCS-09` | conteúdo novo em 2026-09-15, revisado em 2026-09-28 (`DOCS-13`) |
| (sem origem) | n/a | [`painel-epico-site/captura-de-leads`](../src/content/docs/painel-epico-site/captura-de-leads.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/iscas-e-notificacoes`](../src/content/docs/painel-epico-site/iscas-e-notificacoes.md) | `DOCS-09` | conteúdo novo em 2026-09-15, revisado em 2026-09-28 (`DOCS-12`) |
| (sem origem) | n/a | [`painel-epico-site/gerencie-os-leads`](../src/content/docs/painel-epico-site/gerencie-os-leads.md) | `DOCS-09` | conteúdo novo em 2026-09-15, revisado em 2026-09-28 (`DOCS-12`) |
| (sem origem) | n/a | [`painel-epico-site/integracoes`](../src/content/docs/painel-epico-site/integracoes.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/privacidade-e-consentimento`](../src/content/docs/painel-epico-site/privacidade-e-consentimento.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/codigo-extra`](../src/content/docs/painel-epico-site/codigo-extra.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/gerenciamento`](../src/content/docs/painel-epico-site/gerenciamento.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/suporte-e-licenca`](../src/content/docs/painel-epico-site/suporte-e-licenca.md) | `DOCS-09` | conteúdo novo em 2026-09-15 |
| (sem origem) | n/a | [`painel-epico-site/seo-do-site`](../src/content/docs/painel-epico-site/seo-do-site.md) | `DOCS-20` | conteúdo novo em 2026-11-05 |
| (sem origem) | n/a | [`painel-epico-site/cabecalho-e-rodape`](../src/content/docs/painel-epico-site/cabecalho-e-rodape.md) | `DOCS-20` | conteúdo novo em 2026-11-05 |
| (sem origem) | n/a | [`primeiros-passos/operacao-do-dia-a-dia`](../src/content/docs/primeiros-passos/operacao-do-dia-a-dia.md) | `DOCS-29` | conteúdo novo em 2026-11-30 |
| (sem origem) | n/a | [`painel-epico-site/ofertas`](../src/content/docs/painel-epico-site/ofertas.md) | `DOCS-30` | conteúdo novo em 2026-11-30 |
| (sem origem) | n/a | [`editar-seu-site/caixa-flutuante`](../src/content/docs/editar-seu-site/caixa-flutuante.md) | `DOCS-30` | conteúdo novo em 2026-11-30 |
| (sem origem) | n/a | [`painel-epico-site/anuncios`](../src/content/docs/painel-epico-site/anuncios.md) | `DOCS-32` | conteúdo novo em 2026-12-07 |

O slug de `01-entenda-o-novo-formato.md` perdeu a palavra "novo" porque slugs
publicados são permanentes e não carregam referência temporal. O prefixo
numérico das fontes é artefato de ordenação do diretório de origem e também
não é levado.

`DOCS-03C` é uma fusão, não uma migração par a par: as duas fontes de FAQ
viram um único artigo, que é o `index` da área `perguntas-frequentes`. A área
existe para o FAQ, então o índice da área vira o artigo em vez de criar um
slug redundante abaixo de um landing vazio. O estado `migrado` fica na fonte
corpo (`FAQ-consolidado.md`, 22 perguntas) e `fundido` na fonte curta
(`FAQ.md`, acessos e autonomia), porque a regra de destino único vale por
migração canônica e fusão é o caso excepcional declarado. As perguntas já
respondidas pelos artigos migrados de `DOCS-03A` e `DOCS-03B` não foram
repetidas: o artigo fundido responde o que só as duas fontes de FAQ cobriam
(andamento do serviço, posts, e-commerce, acessos e a Área de Clientes) e
linka os artigos para o restante. O preâmbulo interno do consolidado ("o
escopo aprovado na proposta prevalece") não é conteúdo público e ficou de
fora, como os prefixos numéricos.

Os dois artigos de `DOCS-03D` são conteúdo novo, sem fonte semente. Os fatos
vêm da decisão de produto
[ADR 0003](../../Area-de-clientes/docs/decisions/0003-suporte-atualizacoes-e-ultima-versao-elegivel.md)
(do workspace Área de Clientes, prazos de suporte e atualizações e regra de
re-download) e do comportamento atual do painel em produção, incluindo os
rótulos exibidos ao cliente (`Suporte até`, `Atualizações até`,
`Sites conectados`, `Remover domínio`, `Atualizações encerradas`, caixa
`Renove seu acesso ao suporte` com o botão `Renovar agora`). A revisão factual
de `G-CONTENT` compara esses dois artigos contra a ADR 0003 e o estado do
painel, não contra a pasta de fontes semente.

Os dois artigos de `DOCS-03E` são conteúdo novo, sem fonte semente, e usam os
títulos e descrições dos cards de tutorial do painel ("Conecte seu domínio com
segurança", "Publique seu site pela primeira vez"). Os fatos vêm da decisão de
produto
[ADR 0007](../../Area-de-clientes/docs/decisions/0007-tipos-de-servico-e-checklists.md)
(do workspace Área de Clientes, cinco etapas do acompanhamento, gate de
lançamento por serviço e itens da etapa de publicação) e dos rótulos reais do
painel em produção, conferidos no código do plugin e no catálogo pt_BR: as
telas de revisão (`Prepare seu site` com `Meu conteúdo está pronto`,
`Revise e aprove` com `Aprovo o conteúdo`), a tarefa `Aponte o seu domínio`
com `Já apontei o domínio` e `Conferindo o site publicado`, a caixa
`Itens desta etapa` (DNS e ativação do domínio, Rotas e endereços,
Redirecionamentos e endereços, Plano de retorno pronto, Revisão segura de
plugins do WordPress, Testes de confiabilidade), o formulário `Envie o acesso
ao seu registrador` (dados guardados criptografados e nunca enviados por
e-mail) e a janela de propagação de até 48 horas com formulário de suporte
como escape. A revisão factual de `G-CONTENT` compara esses dois artigos
contra a ADR 0007 e o estado do painel, não contra a pasta de fontes semente.

Os doze artigos de `DOCS-09` são conteúdo novo, sem fonte semente, e cobrem a
operação das seções do painel do kit `epico-base` no WordPress (nove abas,
submenu Licença e telas de leads e iscas). A origem factual é o código do kit
em `Produto/Kits/epico-base`, lido por análise nesta sessão no commit de
referência `8b7c7cdae1ed62d7332e10d1a9195af9e7a295b2` (plugin na versão
1.24.1, 2026-09-14): as definições de campo de `wp/settings/` e
`wp/includes/`, os catálogos de rótulos em `wp/languages/epico-base-pt_BR.po`,
os manifestos do Switchboard, os consumidores REST que o build do site lê e o
histórico de decisões do próprio repositório do kit. Os rótulos citados nos
artigos são os pt_BR servidos ao cliente. A revisão factual de qualquer artigo
desta área compara o texto contra esse commit do kit, e a motivação de cada
opção vem dos docblocks e do histórico git registrados lá. Nada foi escrito
no repositório do kit a partir deste acervo.

## Revisão de 2026-10-02 (DOCS-14)

Os doze guias do painel foram cruzados com as definições atuais das nove
abas do kit epico-base em WordPress/pt_BR, seus consumidores e a fonte Git
`36f63d6b8e47248c6a27197d1dfe543423b37a99`. A fonte canônica já tinha alterações
locais de QA do owner. A matriz de campos, os limites dessa fotografia e as
correções factuais ficam em `qa-painel-tutoriais-2026-10-02.md`. A revisão
substitui a referência antiga de DOCS-09 para os guias revistos, sem prometer
que o código local já foi promovido a um pacote de plugin.

## Revisão de 2026-11-05 (DOCS-20)

Varredura do painel e dos blocos do kit epico-base no plugin 2.0.19, fonte Git
`e696503ba1c2e659b75e94924fe046f7fbf1728b` com árvore limpa, lida por
definições reais de campos em WordPress/pt_BR (onze abas, caixas do editor,
perfil do usuário e os catorze blocos de cabeçalho e rodapé), tooltips e
descrições do painel, catálogo pt_BR e docblocks. Dois artigos novos (aba SEO
e tela Cabeçalho e rodapé) e oito guias revistos. A matriz de lacunas e os
limites da conferência ficam em `qa-painel-tutoriais-2026-11-05.md`. Nada foi
escrito no repositório do kit a partir deste acervo.

## Guia de operação do dia a dia (DOCS-29)

O guia `primeiros-passos/operacao-do-dia-a-dia` foi escrito em 2026-11-30
contra o plugin 2.2.15 do kit epico-base, fonte Git
`bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1` com árvore limpa: menu e tipos de
conteúdo do painel (`wp/includes/offers/`, `wp/modules/lead-generation/`),
curadoria do editor (`wp/includes/editor-curation.php` e
`wp/assets/admin/js/editor-group.js`), projeção estática dos blocos core
(`core/src/lib/projection/core-transform.ts`) e rótulos pt_BR de
`wp/languages/epico-base-pt_BR.po`. Nada foi escrito no repositório do kit a
partir deste acervo.

## Ofertas e caixa flutuante (DOCS-30)

Os guias `painel-epico-site/ofertas` e `editar-seu-site/caixa-flutuante` foram
escritos em 2026-11-30 contra a mesma fonte do `DOCS-29` (plugin 2.2.15,
commit `bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1`, árvore limpa). Ofertas:
`wp/includes/offers/` (registro, travas de uso, coluna Em uso, contrato de
campos em `dto-contract.json`) e `wp/offers/` (bloco raiz e bloco de
referência). Caixa flutuante: `wp/assets/admin/js/editor-group.js`,
`wp/includes/editor-curation.php` (conteúdo e controles do Grupo) e
`ui/epico-base/src/styles/prose.css` (largura e fronteira de 768 px). Rótulos
pt_BR de `wp/languages/epico-base-pt_BR.po`. Nada foi escrito no repositório
do kit a partir deste acervo.

## Atualização para o plugin 2.2.15 (DOCS-31)

Os guias do painel revistos no `DOCS-20` contra o plugin 2.0.19 foram
atualizados em 2026-11-30 para o plugin 2.2.15 do kit epico-base, fonte Git
`bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1` com árvore limpa. A conferência
cobriu o intervalo `e696503b..bc9dc8e1` por definições reais de campos em
WordPress/pt_BR (52 caixas Meta Box e os 34 campos da lateral do editor), pela
diferença dos catálogos pt_BR e pelos docblocks. Guias alterados: SEO, Blog,
Recursos, Identidade visual, Publicação, Gerenciamento, Captura de leads,
Cabeçalho e rodapé, Suporte e licença, a introdução do painel e o guia do dia
a dia. A matriz de mudanças e os limites ficam em
`qa-painel-tutoriais-2026-11-30.md`. Nada foi escrito no repositório do kit a
partir deste acervo.

## Anúncios (DOCS-32)

O guia `painel-epico-site/anuncios` foi escrito em 2026-12-07 por pedido
direto do owner, a partir do QA do cadastro de anúncios do plugin Épico Site
2.4.6 (kit `epico-base`, release certificada em 2026-12-07), com o conteúdo
repassado pela sessão do kit. Os formatos da seção "Imagem do banner" são os
formatos padrão do guia de tamanhos do Google AdSense
(support.google.com/adsense/answer/6002621), por correção do owner no mesmo
dia, que descartou as dimensões derivadas das larguras do layout. A
âncora `#imagem-do-banner` é destino do mapa `tutorial-links.php` do kit.
Nada foi escrito no repositório do kit a partir deste acervo.

Em 2026-12-07, por decisão do owner (`DOCS-33`), as redes de anúncios saíram
do guia, que passou a cobrir só Banner próprio e Link de afiliado. O campo
Formato, a prévia e o campo Destino vêm dos commits `23c12c0f` e `b60c9758`
do kit, descritos pela sessão do kit e ainda não lançados.
