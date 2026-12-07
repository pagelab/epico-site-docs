# Fila de implementação — Tutoriais Épico Site

> Ordem primária por dependência e prioridade. A complexidade estima o tamanho
> de uma sessão: `P` até meia sessão, `M` uma sessão, `G` duas ou mais sessões.
> Um gate humano ou externo nunca é promovido a PASS por evidência técnica.

## Ordem executiva

| Ordem | ID | Prioridade | Complexidade | Entrega | Estado | Dependência ou gate |
| ---: | --- | :---: | :---: | --- | --- | --- |
| 1 | `DOCS-00` | P0 | P | Autoridades, fronteiras, gates e fila persistente | concluído | ordem do owner de 2026-09-07 |
| 2 | `DOCS-01` | P0 | M | Repo e scaffold Starlight reproduzíveis | concluído | `DOCS-00` |
| 3 | `DOCS-02` | P0 | M | Modelo de conteúdo, slugs, lint editorial e estrutura das seis áreas | concluído | `DOCS-01` |
| 4 | `DOCS-03A` | P0 | M | Migrar fundamentos e edição, com mapa de proveniência | concluído | `DOCS-02` |
| 5 | `DOCS-03B` | P0 | M | Migrar preços, hospedagem, suporte e propriedade | concluído | `DOCS-03A` |
| 6 | `DOCS-03C` | P0 | M | Fundir os dois FAQs sem duplicação | concluído | `DOCS-03B` |
| 7 | `DOCS-03D` | P0 | M | Escrever tutoriais de licenças e downloads | concluído | `DOCS-03C` |
| 8 | `DOCS-03E` | P0 | M | Escrever tutoriais de domínio e publicação | concluído | `DOCS-03C` |
| 9 | `DOCS-04A` | P0 | M | Gerador puro e endpoint do índice JSON | concluído | `DOCS-02` |
| 10 | `DOCS-04B` | P0 | G | Página `/busca/` e cliente de busca defensivo | concluído | `DOCS-04A` |
| 11 | `DOCS-04C` | P0 | M | Testes adversariais e limites do índice | concluído | `DOCS-04B` |
| 12 | `DOCS-05` | P0 | M | Tema próprio, fontes locais, contraste e orçamento de desempenho | concluído | `DOCS-01` |
| 13 | `DOCS-06` | P0 | M | Sitemap, llms, robots, headers, CSP e configuração estática do Worker | concluído | `DOCS-04C`, `DOCS-05` |
| 14 | `DOCS-07` | P0 | M | QA local completo e preview pronto para aceite | concluído | `DOCS-03A` a `DOCS-06` |
| 15 | `G-CONTENT` | P0 | Humano | Aceite factual, comercial e editorial do owner | aceito 2026-09-10 | `DOCS-07` |
| 16 | `G-VISUAL` | P0 | Humano | Aceite visual e acessível do owner | aceito 2026-09-10 | `DOCS-07` |
| 17 | `DOCS-08` | P1 | M | Repo remoto, Workers Builds, preview, produção, DNS e rollback | concluído | `G-CONTENT` ✅, `G-VISUAL` ✅, `G-CLOUDFLARE` |
| 18 | `DOCS-09` | P1 | G | Tutoriais de operação do painel do kit `epico-base` | concluído | ordem do owner de 2026-09-15 |
| 19 | `PANEL-01A` | P1 | M | `DocsSite`, cards, categorias, CSP e i18n no plugin | bloqueado | ordem do owner; Docs publicado e conferido em 2026-09-15 |
| 20 | `PANEL-01B` | P1 | G | Busca defensiva e acessível em `shell.js` | bloqueado | `PANEL-01A` |
| 21 | `PANEL-02` | P1 | G | Smokes, mutações, suíte, release e verificação do plugin | bloqueado | `PANEL-01B`, aceite separado |
| 22 | `DOCS-10` | P1 | P | Clique no ícone de corrente copia o deep link do título | concluído | ordem do owner de 2026-09-15 |
| 23 | `DOCS-14` | P1 | G | QA de todas as opções e tutoriais do painel atual | concluído | ordem do owner de 2026-10-02 |
| 24 | `DOCS-15` | P1 | P | CORS estreito no `/search-index.json` para a busca do painel | concluído em 2026-10-09 (PR #5, merge `1a3d44b`, produção 16/16) | pedido da sessão Área de Clientes (`PANEL-01B`) de 2026-10-09 |
| 25 | `DOCS-16` | P1 | M | Vocabulário editorial por guia e índice de busca versão 2 | concluído em 2026-10-10 (PR #6, merge `ed1999a`, produção 16/16) | QA do owner de 2026-10-10 na busca do painel; painel 0.137.0 já aceita a versão 2 |
| 26 | `DOCS-17` | P1 | M | Busca `/busca/` tolerante, com o mesmo ranking do painel | concluído em 2026-10-10 (PR #7, merge `bd4a186`, produção 16/16) | ordem do owner de 2026-10-10, depois do `DOCS-16` |
| 27 | `DOCS-18` | P1 | P | Keywords de queda no guia de domínio e prefixo a 0,7 como no painel 0.137.1 | concluído em 2026-10-10 (PR #8, merge `6562017`, produção 16/16) | ordem do owner de 2026-10-10; painel 0.137.1 já em produção |
| 28 | `DOCS-19` | P1 | P | Guia da aba Blog contra o plugin 1.70.0, texto sobre as cores da marca e remissão do carregamento contínuo | concluído em 2026-10-24 (conteúdo `e778251`, gate destravado em `ec8e7f8`, produção 16/16 na versão `7ccc279d`) | ordem direta do owner de 2026-10-24 |
| 29 | `DOCS-20` | P1 | M | Varredura do painel e dos blocos do kit 2.0.19, tutoriais ausentes e paridade do índice da Área de Clientes | concluído em 2026-11-05 (conteúdo `f2d840d`, produção 16/16) | ordem direta do owner de 2026-11-05 |
| 30 | `DOCS-21` | P1 | P | Conferir o plugin Área de Clientes 0.170.3 instalado contra o acervo público e o índice | concluído em 2026-11-05 (sonda sem FAIL nem WARN) | ordem direta do owner de 2026-11-05 |
| 31 | `DOCS-22` | P1 | P | Guia de resolução de problemas: publicação falha com 403 por causa da CDN da Hostinger | concluído em 2026-11-07 (PR #9, merge `e7ccdb2`, produção 16/16) | pedido da sessão do kit `epico-base` (releases 2.0.38 a 2.0.41, classificação `host-cdn-block`) |
| 32 | `DOCS-23` | P1 | P | Filtro da imagem do hero no light mode e pergunta do 403 da Hostinger no FAQ | concluído em 2026-11-07 (PR #10, merge `9606b47`, produção 16/16) | ordem direta do owner de 2026-11-07 |
| 33 | `DOCS-24` | P1 | P | Hover e foco dos links da sidebar na cor de destaque | concluído em 2026-11-07 (PR #12, merge `b1e4444`, produção 16/16) | QA do owner de 2026-11-07 |
| 34 | `DOCS-25` | P1 | P | Garantia de 30 dias em Suporte e propriedade e no FAQ (trilha D do Brain #44) | concluído em 2026-11-22 (PR #15, merge `6687c55`, produção 16/16) | Brain #41, Emenda I, e termos revisados pelo advogado (owner, 2026-11-22) |
| 35 | `DOCS-26` | P1 | P | FAQ: agendamento depois da compra, pela Área de Clientes (Brain #41, Emenda I8) | concluído em 2026-11-23 (PR #17, merge `021a9fa`, produção 16/16) | Emenda I8 do owner (2026-11-22) e cláusula 5 dos termos |
| 36 | `DOCS-27` | P1 | P | FAQ: respostas do owner de 23/11 (preço e serviços, custo do site final, plugin específico, templates) | concluído em 2026-11-24 (PR #21, merge `94fbe8a`, produção 19/19) | respostas do owner de 2026-11-23 (Brain #44) |
| 37 | `DOCS-28` | P1 | P | FAQ: reembolso automático sem agendamento até o 20º dia (Brain #41, I8, cláusula 5.5 dos termos) | concluído em 2026-11-24 (PR #19, merge `9f0d465`, produção 19/19) | decisão do owner de 2026-11-23 (Brain `31a9356`) e cláusula 5.5 dos termos |
| 38 | `DOCS-29` | P1 | P | Guia de operação do dia a dia em Primeiros passos (headless, tempo de publicação, recursos do plugin, sobrescrita no editor, plugins e blocos permitidos) | concluído em 2026-11-30 (PR #26, merge `a7cef9b`, produção 19/19) | ordem direta do owner de 2026-11-30 |
| 39 | `DOCS-30` | P1 | P | Tutoriais de Ofertas (`/painel-epico-site/ofertas/`) e da Caixa flutuante (`/editar-seu-site/caixa-flutuante/`) com passo a passo de criar, personalizar e inserir | concluído em 2026-11-30 (PR #28, merge `302e936`, produção 19/19) | ordem direta do owner de 2026-11-30, lacuna vista no `DOCS-29` |
| 40 | `DOCS-31` | P1 | P | Atualizar os guias do painel do plugin 2.0.19 para o 2.2.15 (SEO, Blog, Recursos, Identidade visual, Publicação, Gerenciamento, Captura, Cabeçalho e rodapé, Suporte) | concluído em 2026-11-30 (PR #30, merge `66e72bb`, produção 19/19) | ordem direta do owner de 2026-11-30, lacuna vista no `DOCS-29` |
| 41 | `DOCS-32` | P1 | P | Guia do cadastro de anúncios do plugin 2.4.6 (`/painel-epico-site/anuncios/`, seção "Imagem do banner" com âncora fixa `#imagem-do-banner` usada pelo plugin) | concluído em 2026-12-07 (PR #32, merge `25abe94`, produção 19/19) | pedido direto do owner de 2026-12-07 (QA do plugin 2.4.6) |
| 42 | `DOCS-33` | P1 | P | Guia de anúncios sem as redes de anúncios (AdSense, Google Ad Manager, Taboola, Outbrain, MGID), que não aparecem para ninguém antes de prontas | concluído em 2026-12-07 (PR #34, merge `afc8736`, produção 19/19) | decisão do owner de 2026-12-07, via sessão do kit |
| 43 | `DOCS-34` | P1 | P | Guia de anúncios: corrigir o aviso de versão do Destino (na 2.4.6 o campo já se chama Destino e aceita `/`, `http://` e `https://`) e a prévia que encolhe para caber na coluna | concluído em 2026-12-07 (PR #36, merge `ea2e1bb`, produção 19/19) | correção da sessão do kit de 2026-12-07, conferida no código da 2.4.6 |
| 44 | `DOCS-35` | P1 | P | Guia de anúncios no plugin 2.4.7: sem o aviso de versão, Destino e imagens conferidos no próprio campo (aviso com o tamanho enviado e o pedido) e campo Relação no lugar de "Link patrocinado" | concluído em 2026-12-07 (PR #38, merge `a6fd9ad`, produção 19/19) | pedido do owner de 2026-12-07, depois da 2.4.7 certificada |

## Critérios por task

### `DOCS-00` — registro e governança

- `AGENTS.md`, `STATE.md`, esta fila e ADR inicial existem.
- Autoridade de conteúdo e separação dos dois ciclos de release estão escritas.
- Gates externos e humanos têm nome e condição de abertura.

### `DOCS-01` — scaffold reproduzível

- Node, npm e dependências diretas estão em versões exatas.
- `package-lock.json` e `npm ci` são obrigatórios.
- Saída é estática, `site` e trailing slash são explícitos.
- Locale raiz é `pt-BR` e a sidebar tem seis grupos explícitos.
- Exemplos do template foram removidos.
- `npm run verify` termina com exit code zero.

### `DOCS-02` — modelo de conteúdo

- Seis diretórios com `index.md` e slugs ASCII permanentes.
- Frontmatter exige `title`, `description`, `topic`, `draft` e `lastReviewed`.
- `topic` usa allowlist e não conflita com `category` do Starlight.
- Lints cobrem slug, travessão longo, ponto e vírgula e conteúdo proibido.

### `DOCS-03A` a `DOCS-03E` — corpus público

- Seis fontes locais migradas sem manter duplicação entre os dois FAQs.
- Artigos faltantes de licença, download, domínio e publicação foram escritos.
- Nenhum preço, prazo ou escopo diverge da fonte vigente.
- Revisões factual, comercial, linguagem, acessibilidade e segurança ficam
  separadas do aceite final do owner.

### `DOCS-04A` a `DOCS-04C` — busca e índice

- Um módulo puro gera o índice usado pelo endpoint e por `/busca/`.
- Drafts, slugs duplicados, URL externa e campos vazios falham no build.
- Índice limita quantidade e bytes e não contém corpo de artigo nem PII.
- `/busca/` é estática, filtra no browser e degrada para navegação manual.
- Testes cobrem payload malformado, URL hostil, timeout e caracteres especiais.

### `DOCS-05` — tema e fontes

- Tema usa apenas variáveis públicas do Starlight e nenhum component override.
- Apenas os dois WOFF2 necessários são copiados.
- Proveniência, licença e SHA-256 estão registrados.
- Contraste claro e escuro, foco, teclado, reduced motion, mobile, LCP e CLS são
  medidos antes do gate visual.

### `DOCS-06` — publicação estática segura

- `_headers`, `robots.txt`, sitemap, 404 e arquivos llms constam na build.
- Política pública permite busca, grounding, citação e treinamento.
- `wrangler.jsonc` usa static assets, data fixa e 404 real, sem SPA fallback.
- Origem `workers.dev` recebe `noindex` e o custom domain permanece indexável.

### `DOCS-07` — QA local

- `npm ci` em árvore limpa e `npm run verify` passam.
- Artefatos construídos, Pagefind, `/busca/`, 404 e headers são inspecionados.
- Preview fica pronto para revisão, sem ser chamado de aceito.

### `DOCS-08` — publicação

- Repo/branch, least privilege, checks, preview e rollback são explícitos.
- Produção só segue após `G-CONTENT` e `G-VISUAL`.
- DNS/TLS, HTTP, CORS, cache, ETag, sitemap, robots, llms e CSP são verificados
  separadamente após o deploy. A regra de CORS vigente é a do `DOCS-15`
  (2026-10-09): sem `Access-Control-Allow-Origin` em nenhum caminho, exceto
  `/search-index.json`. Os checkpoints abaixo que dizem "CORS sem ACAO"
  registram a regra de sua data.

### `DOCS-09` — tutoriais do painel do kit

- Cada seção do painel do kit `epico-base` no WordPress tem tutorial cobrindo
  as opções disponíveis: nove abas, submenu Licença e telas de leads e iscas.
- Os fatos vêm do código do kit em um commit de referência registrado na
  proveniência, com rótulos pt_BR do catálogo de tradução do plugin.
- Nenhuma escrita acontece no repositório do kit a partir deste acervo.
- Os slugs da nova área `painel-epico-site` são ASCII e permanentes, porque o
  painel do kit deve linkar as páginas correspondentes no futuro.
- A política editorial vigente vale integralmente (vocabulário dos serviços,
  pontuação, sem PII, escolha entre fazer sozinho e contratar).

### `DOCS-10` — cópia do deep link de títulos

- O clique simples no ícone de corrente copia a URL absoluta da seção (com o
  fragmento percentual-codado), sem navegar; clique com modificador e botões
  do meio/direito seguem nativos.
- O script é público, estático e sem dependência: coberto pela CSP por
  `'self'`, sem script inline novo e portanto sem hash novo no `_headers`.
- Sem JavaScript o link continua navegando para o fragmento, como hoje.
- O feedback usa o par de botão já medido pelo gate de contraste e uma
  região live anuncia a cópia para leitores de tela.
- Escreve no DOM apenas por APIs de texto, nunca `innerHTML`.

### `DOCS-11` — âncoras por seção do painel do kit

- Cada título de seção do painel do kit tem uma âncora própria neste acervo,
  porque o botão de tutorial ao lado do título aponta para o fragmento e não
  só para o artigo da aba.
- Três temas viviam como item de lista dentro de uma seção maior e ganharam
  subseção própria com explicação completa: Google Tag Manager, Google
  Analytics e Meta Pixel na aba Integrações, e os três grupos do editor
  (módulos de monetização, blocos de seção e blocos de post) na aba Recursos.
- Os destinos de terceiros que o painel abria direto (Turnstile e Preferred
  Sources) passam a ser referência dentro da seção correspondente, para o
  leitor continuar alcançando a fonte oficial.
- Slugs de artigo permanecem intactos. O que muda é a estrutura interna, e
  âncoras antigas continuam válidas.
- Nenhuma escrita acontece no repositório do kit a partir deste acervo.

### `DOCS-12` — entrega protegida das iscas digitais

- Pedido direto do owner na sessão do kit `epico-base` (plugin 1.41.0 e 1.42.0):
  o arquivo da isca deixou de ser publicado no site. Cada inscrição confirmada
  recebe um link temporário de uma hora, e o arquivo vai para uma pasta
  privada da biblioteca de mídia.
- O interruptor "Ocultar o conteúdo das iscas digitais" saiu do painel, então
  a seção correspondente sai do artigo `iscas-e-notificacoes`. O plugin
  1.41.0 já não aponta para essa âncora.
- Nenhum slug de artigo muda. Nenhuma escrita acontece no repositório do kit a
  partir deste acervo.

### `DOCS-13` — aba Recursos reorganizada em quatro sub-abas

- Pedido direto do owner na sessão do kit `epico-base` (plugin 1.44.0): a aba
  Recursos passou a ter quatro sub-abas (Geral, Interação, Experiência e
  Módulos) e ganhou grupos novos. O artigo `recursos-do-site` não descrevia
  vários grupos que já existiam no painel.
- Grupos documentados pela primeira vez: Estrutura do post, Recursos adicionais
  (antes "Recursos de leitura"), Imprimir, Barra de ferramentas do post,
  Experiência de leitura (antes "Preferências de leitura"), Listagens de posts
  e Rolar para o topo.
- Os dois últimos já eram chamados pelo painel e a sonda do kit acusava a âncora
  ausente. O botão Fixar barra de compartilhamento sai de Compartilhamento e vai
  para a Barra de ferramentas do post.
- Nenhum slug de artigo muda e as âncoras que já existiam continuam nos mesmos
  títulos. Nenhuma escrita acontece no repositório do kit a partir deste acervo.

### `DOCS-15` — CORS estreito para a busca do painel

- Pedido da sessão do workspace Área de Clientes (`PANEL-01B`, medido em
  2026-10-09): o navegador em `https://app.epico.site` lê
  `https://tutoriais.epico.site/search-index.json` com `fetch` cross-origin
  (`mode: 'cors'`, `credentials: 'omit'`, `redirect: 'error'`). A resposta não
  trazia `Access-Control-Allow-Origin`, então o navegador bloqueava a leitura e
  o painel caía no mapa fechado com a mensagem de indisponível.
- `public/_headers` ganha a regra do caminho único `/search-index.json` com
  `Access-Control-Allow-Origin: https://app.epico.site`. Nunca `*`, nunca
  outra origem, sem `Access-Control-Allow-Credentials`, sem tratamento de
  preflight (o pedido é um GET simples). Os headers da regra global `/*`
  continuam valendo para o caminho porque o Cloudflare une as regras que casam.
- Nenhum outro caminho recebe CORS. A origem de dev local do Studio
  (`http://localhost:8890`) fica bloqueada de propósito e a busca mostra a
  mensagem de indisponível em dev local, o que é aceito.
- A política passa a ser guardada por duas camadas: o gate
  `scripts/check-publishing.mjs` (no `verify`) falha se o índice perder a
  regra, se o valor não for exatamente a origem do painel, se houver qualquer
  header `Access-Control-*` fora do `/search-index.json` ou qualquer
  header de CORS além do Allow-Origin nele; a sonda
  `scripts/probe-production.mjs` confere o mesmo em produção, incluindo que o
  valor é fixo e não refletido da origem pedida.
- Fecha o lado do acervo da dependência de `PANEL-01B`. O lado do plugin já
  está implementado no workspace Área de Clientes e nenhum arquivo dele é
  escrito a partir daqui.

### `DOCS-16` — vocabulário editorial e índice de busca versão 2

- Origem: QA do owner em 2026-10-10 na busca de tutoriais do painel em
  `app.epico.site`. A busca só achava palavras exatas e 14 de 20 perguntas
  comuns ficaram sem resultado ("domain", "dns", "boleto", "renovar
  licença"...). O owner escolheu "vocabulário + tolerância", não busca por IA:
  o sentido mora no acervo, como keywords editoriais por guia, e o painel
  (plugin 0.137.0, já em produção) tolera digitação e já aceita o índice
  versão 2. O leitor do painel recusa chaves desconhecidas, por isso o painel
  foi publicado primeiro.
- Contrato v2 de `/search-index.json` (`src/lib/search-index.mjs`):
  `version: 2` e toda entrada com exatamente `url`, `title`, `description`,
  `topic`, `lastReviewed` e `keywords`. `keywords` é uma lista, que pode ser
  vazia, de no máximo 40 termos. Cada termo é aparado, não vazio, tem até 80
  caracteres, não tem caractere de controle nem bidirecional e passa pela
  mesma varredura de PII dos outros campos (e-mail, caminho local,
  localhost). Entrada que viola qualquer regra falha o BUILD (barreira do
  produtor). Tetos de 256 KiB e 200 entradas mantidos. Entrada ou chave da
  versão 1 não se mistura.
- Barreiras do produtor além do contrato, todas no build: termo repetido
  (comparação sem acento e sem caixa), termo com espaço nas pontas (nunca
  aparado em silêncio) e caractere de controle ou bidi também em `title` e
  `description`, porque o leitor do painel descarta a entrada inteira nesses
  casos e o produtor nunca pode gerar o que o painel recusa.
- Frontmatter: campo opcional `keywords`, lista em bloco com um termo por
  linha, padrão lista vazia no schema da coleção. Os termos não aparecem na
  página nem no resultado renderizado, servem só para achar o guia.
- Busca `/busca/`: o consumidor aceita só a versão 2 e pontua keywords com os
  pesos do painel (título 4, keywords 3, descrição 2, área 1). Ela continua
  literal (substring, todos os tokens obrigatórios), sem a tolerância a erro
  de digitação do painel.
- Pergunta que nenhum guia responde não vira keyword do guia mais próximo. É
  decisão de conteúdo do owner.
- Nenhuma escrita no repositório da Área de Clientes. A conferência do lado
  do painel é somente leitura (`tests/docs-links-probe.php`, seção 5).

### `DOCS-17` — busca `/busca/` tolerante como a do painel

- Ordem do owner em 2026-10-10, logo depois do `DOCS-16`: a `/busca/` usava
  substring literal com todas as palavras obrigatórias, então "como aponto meu
  domínio", "my site is down" ou "dominoi" não achavam nada no acervo e
  achavam no painel.
- `filterSearchEntries` em `src/lib/search-client.mjs` passa a espelhar regra
  por regra o ranking do painel (`assets/js/shell.js` do plugin, 0.137.0):
  palavras inteiras dobradas, palavras de ligação em português, inglês e
  espanhol, redução leve de plural, escada de encontro (igual 1, raiz por
  plural 0,95, prefixo 0,8, raiz comum de seis letras 0,7, erro de digitação
  com transposição 0,6, palavra dentro de palavra 0,5), raridade da palavra no
  acervo, limiar de metade do peso das palavras conhecidas e bônus de título.
  O teto de 30 resultados e de 12 palavras continua, e a consulta é lida até
  100 caracteres como no painel.
- Critério de pronto: as duas buscas devolvem a mesma lista, na mesma ordem,
  sobre o índice real. O conjunto de aceite do vocabulário (33 consultas) põe o
  guia certo entre os três primeiros, e as lacunas seguem sem resultado.
- Fora do recorte: mudar o ranking do painel. Falso positivo compartilhado
  fica registrado para a sessão do painel decidir, sem divergir daqui.

### `DOCS-18` — "my site is down" em primeiro no guia de domínio

- Ordem do owner em 2026-10-10: acrescentar ao guia
  `/dominio-e-publicacao/conecte-seu-dominio/` as keywords "down", "site
  down", "site is down", "website down", "offline" e "site offline", para que
  "my site is down" traga esse guia em primeiro. O painel 0.137.1 já está em
  produção com o prefixo de palavra a 0,7.
- Só as keywords não bastam: com o prefixo a 0,8 do `DOCS-17`, "down" em
  "downloads" no título de `/licencas-e-downloads/` vale 4 x 0,8 = 3,2 e vence
  a keyword inteira "down" (3 x 1). A `/busca/` passa a espelhar a regra do
  0.137.1 (prefixo 0,7, keyword inteira 3 vence fragmento no título 2,8),
  mantendo o critério do `DOCS-17` de as duas buscas devolverem a mesma lista.
- Critério de pronto: na `/busca/` e no painel, "my site is down", "site
  down", "site is down", "website down", "offline", "site offline", "website
  offline" e "meu site caiu" põem o guia de domínio em primeiro, "download"
  continua na área de downloads e as 33 consultas de aceite seguem no top três.
- Fora do recorte: "down" sozinho continua com a área de downloads em
  primeiro (título cobrindo a palavra ganha o bônus de 3), igual no painel.

### `PANEL-01A`, `PANEL-01B` e `PANEL-02` — integração WordPress

- Trabalho ocorre em sessão própria no workspace `Area-de-clientes`.
- A regra de CORS do índice no lado do acervo é o `DOCS-15`.
- O plugin mantém mapa fechado de URLs e não hospeda conteúdo.
- Índice remoto é não confiável, limitado, validado e renderizado sem HTML.
- `connect-src` recebe apenas o host necessário e `form-action 'self'` permanece.
- PASS técnico, release instalada e aceite visual continuam estados distintos.

## Checkpoint de 2026-09-07

- `DOCS-00`, `DOCS-01` e `DOCS-02` concluídos localmente.
- `npm ci` reproduz o lockfile em árvore limpa (reconferido após a auditoria,
  zero vulnerabilidades).
- `npm run verify`: Astro Check sem diagnósticos, lint limpo, 4 testes em 2
  arquivos, build estática de 8 páginas e auditoria com zero vulnerabilidades.
- Auditoria completa do scaffold (mesmo dia): `sharp` direto removido (o pin
  0.35.3 não unificava com o range `^0.35.4` do Astro e criava cópia órfã),
  `@types/node` alinhado à major do runtime (`24.13.3`), sidebar derivada de
  `src/lib/topics.mjs` como fonte única das seis áreas, e lint de conteúdo com
  barreiras anti-XSS (`<script`, manipulador `on*=`, link `javascript:` fora de
  fences), provadas por arquivo-sonda.
- Pagefind, sitemap e os três arquivos `llms*.txt` foram gerados.
- Os avisos de build sobre a coleção i18n vazia e o conteúdo 404 ainda não criado
  pertencem a `DOCS-06` e não foram silenciados.
- Commit local do scaffold executado (a pedido do owner); nenhum remoto, push
  ou deploy foi executado.

## Checkpoint de 2026-09-08

- Segunda auditoria completa do scaffold a pedido do owner, sem abrir `DOCS-03A`.
- `allowScripts` do `package.json` reescrito no formato canônico do npm 11.19
  via `npm install-scripts approve`/`deny`: esbuild agora pinado por versão
  (`0.28.1` e `0.28.2`), workerd pinado e `fsevents` negado. A auditoria
  confirmou que o campo é o mecanismo real do npm: dependências sem cobertura
  têm scripts de instalação bloqueados por padrão.
- Novo passo de gate `scripts/check-install-scripts.mjs` no `npm run verify`:
  como `npm install-scripts ls` é apenas informativo (sempre exit 0), o script
  falha o gate quando existe pacote com script de instalação sem cobertura
  explícita. Prova por sonda: campo vazio lista os pacotes e sai com exit 1.
- `scripts/lint-content.mjs` refatorado em módulo testável com execução direta
  preservada: cercas de código seguem o CommonMark (fechamento exige mesmo
  caractere, comprimento igual ou maior e linha limpa), cerca não fechada até o
  fim do arquivo virou violação e as barreiras anti-XSS passam a cobrir
  `href`/`src` com `javascript:` e `data:text/html` e tags brutas `<iframe>`,
  `<object>`, `<embed>` e `<form>` fora de cerca.
- As sondas de segurança viraram regressão permanente em
  `tests/lint-policy.test.ts` (25 testes, com contraparte limpa por barreira) e
  o scaffold ganhou teste que exige `allowScripts` presente e bem formado.
- `npm ci` reproduz o lockfile sem avisos de install-scripts. `npm run verify`:
  Astro Check sem diagnósticos, lint limpo, 30 testes em 3 arquivos, build de 8
  páginas, zero vulnerabilidades e política de scripts PASS.
- Nenhuma versão de dependência mudou: `@types/node` segue a major do runtime e
  TypeScript 7 é major nova sem ganho para o gate.
- Mudanças commitadas e enviadas por push, a pedido do owner, para o remoto
  privado `pagelab/epico-site-docs` (branch `main`, conta conectada ao
  Cloudflare). O remoto provisório `EpicoStudio/epico-site-docs` foi removido
  por ordem do owner no mesmo dia. `DOCS-08` segue
  bloqueado: preview, produção, DNS, rollback, least privilege e a política de
  visibilidade do remoto não foram definidos. Os avisos de coleção i18n vazia e
  404 ausente continuam atribuídos a `DOCS-06`.

## Checkpoint de 2026-09-08: DOCS-03A

- `01-entenda-o-novo-formato.md` migrado para
  `primeiros-passos/formatos-de-publicacao.md` e `03-edicao-e-personalizacao.md`
  para `editar-seu-site/edicao-e-personalizacao.md`. O slug do primeiro perdeu
  "novo" por ser referência temporal em slug permanente, e os prefixos
  numéricos das fontes não foram levados.
- Ajustes editoriais aplicados apenas onde as regras do acervo exigem: pontos e
  vírgula removidos (lista de serviços e duas frases da fonte 03) e "setup"
  como referência ao serviço trocado por `Setup Headless` (título de seção,
  "depois do setup", "setup básico", "ativação do setup"). O restante do corpo
  é fiel à fonte.
- `docs/provenance.md` criado como mapa de proveniência do corpus: registra as
  seis fontes em `Produto/Area-de-clientes/docs/knowledge-base/`, o commit de
  referência de cada migração (para o diff da revisão factual em `G-CONTENT`),
  destino canônico, task e estado, incluindo as linhas de conteúdo novo de
  `DOCS-03D` e `DOCS-03E`.
- `tests/provenance.test.ts` guarda o mapa: as seis fontes nomeadas aparecem
  uma única vez, toda linha "migrado" aponta para artigo existente com topic
  correspondente ao diretório e nenhum destino canônico é compartilhado.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos, lint
  limpo, 33 testes em 4 arquivos, build de 10 páginas com as duas novas
  (/primeiros-passos/formatos-de-publicacao/ e
  /editar-seu-site/edicao-e-personalizacao/), zero vulnerabilidades e política
  de install scripts PASS.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Commit local e push
  para `pagelab/epico-site-docs` executados a pedido do owner em 2026-09-08.

## Checkpoint de 2026-09-08: DOCS-03B

- `02-precos-e-hospedagem.md` migrado para
  `servicos-e-suporte/precos-e-hospedagem.md` e `04-suporte-e-propriedade.md` para
  `servicos-e-suporte/suporte-e-propriedade.md`, sem os prefixos numéricos das fontes.
- Ajustes editoriais aplicados apenas onde as regras exigem: pontos e vírgula
  removidos (três frases da fonte 02, dois itens da lista de serviços e três frases
  da fonte 04), travessão longo do parágrafo de operação gerenciada trocado por
  oração entre vírgulas e "setup" como referência ao serviço trocado por
  `Setup Headless` ("depois do setup", "preço do setup", "pertencem ao setup" e o
  título "O setup técnico já coloca meu novo site no ar imediatamente?"). A expressão
  "o setup existente" da fonte 02 foi mantida por se referir à configuração atual do
  WordPress do cliente, não ao serviço.
- `docs/provenance.md` atualizado com o commit de referência de cada fonte
  (`e32bc9c9d1bebd1c9c90cbe74838a1c6ed7c19fc` para `02-precos-e-hospedagem.md` e
  `eec17af7d3984c45cf82be8c9fd8a925b3888ab5` para `04-suporte-e-propriedade.md`),
  guardado por `tests/provenance.test.ts`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos, lint limpo, 33
  testes em 4 arquivos, build de 12 páginas com as duas novas
  (/servicos-e-suporte/precos-e-hospedagem/ e
  /servicos-e-suporte/suporte-e-propriedade/), zero vulnerabilidades e política de
  install scripts PASS.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Nenhum commit ou push foi
  executado nesta sessão: aguardam ordem do owner.

## Checkpoint de 2026-09-08: DOCS-03C

- `FAQ.md` e `FAQ-consolidado.md` foram fundidos num artigo único, que é o
  `index` da área `perguntas-frequentes`. A área existe para o FAQ, então o
  índice da área vira o artigo, em vez de criar um slug redundante abaixo de um
  landing vazio. As duas fontes deixam de existir como artigos separados e não
  há duplicação entre elas.
- O artigo fundido responde apenas o que só as duas fontes de FAQ cobriam:
  o que acontece com o site durante o trabalho, preservação de posts,
  e-commerce, acessos e controle de contas e a Área de Clientes. As perguntas
  já respondidas pelos artigos de `DOCS-03A` e `DOCS-03B` não foram repetidas:
  o artigo linka os quatro artigos migrados numa seção final de encaminhamento.
- Ajustes editoriais limitados às regras: o ponto e vírgula da fonte
  (`contas devem permanecer em nome do cliente; a equipe Épico recebe`) virou
  oração coordenada, "No headless" virou "No modelo headless" e o prefixo
  numérico e o preâmbulo interno do consolidado ("o escopo aprovado na proposta
  prevalece sobre exemplos gerais deste arquivo") não são conteúdo público e
  ficaram de fora.
- `docs/provenance.md`: as duas linhas de FAQ saíram de "a definir" e ganharam
  commit de referência (`e32bc9c9d1bebd1c9c90cbe74838a1c6ed7c19fc` para
  `FAQ.md` e `3b1b075a1ce3c22fd8c62cac4e9bd4212e3a18d9` para
  `FAQ-consolidado.md`), destino `perguntas-frequentes/index` e estados
  distintos: `migrado` no consolidado (corpo principal) e `fundido` no FAQ
  curto, porque fusão é a exceção declarada à regra de destino único.
- `tests/provenance.test.ts` estendido: linhas `fundido` também precisam
  apontar para artigo canônico existente, com topic do diretório. Prova por
  mutação: trocar o destino da linha `fundido` por "a definir" derruba o teste,
  e a restauração ficou idêntica ao snapshot.
- Incidente externo ao recorte, remediado na mesma sessão: `npm audit` passou a
  reportar 3 vulnerabilidades high (`sharp <0.35.4`, GHSAs de libheif) na cadeia
  `wrangler 4.129.1 → miniflare 5.20260907.0-alpha → sharp 0.35.2`, com o mesmo
  lockfile que passou verde na sessão do `DOCS-03B` horas antes, o que indica
  atualização do banco de advisories e não mudança local. O wrangler 4.130.0
  existe, mas o miniflare mais novo continua exigindo `sharp 0.35.2`, então bump
  não resolve. Remediação: `overrides` de `"sharp": "^0.35.4"` no
  `package.json`, que unifica a árvore em `0.35.4` (a versão que o Astro já
  usava), com lockfile regenerado. O `wrangler` continua em `4.129.1`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos, lint
  limpo, 33 testes em 4 arquivos, build de 12 páginas, zero vulnerabilidades e
  política de install scripts PASS. Os avisos de coleção i18n vazia e 404
  ausente continuam atribuídos a `DOCS-06`.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Nenhum commit ou
  push foi executado nesta sessão: seguem aguardando ordem do owner, junto com
  as mudanças não commitadas do `DOCS-03B`.

## Checkpoint de 2026-09-08: DOCS-03D

- Dois artigos novos na área `licencas-e-downloads`:
  `licencas-e-downloads/licencas-e-prazos.md` ("Consulte suas licenças e
  prazos") e `licencas-e-downloads/baixar-arquivos.md` ("Baixe os arquivos do
  seu produto"), ambos conteúdo novo, sem fonte semente.
- Os fatos foram derivados da decisão de produto
  [ADR 0003](../Area-de-clientes/docs/decisions/0003-suporte-atualizacoes-e-ultima-versao-elegivel.md)
  do workspace Área de Clientes (uso permanente, suporte de 100 dias,
  atualizações por 12 meses, re-download da última versão elegível e renovação
  sem cobrança retroativa) e do comportamento atual do painel em produção. Os
  rótulos citados nos artigos foram conferidos no código do plugin e no
  catálogo pt_BR: `Suporte até`, `Atualizações até`, `Sites conectados`,
  `Conectado`, `Remover domínio`, `Atualizações encerradas` e a caixa
  `Renove seu acesso ao suporte` com o botão `Renovar agora`, que leva ao card
  `Suporte adicional` da seção Serviços.
- Escopo deliberado: os artigos não repetem o que as áreas de Serviços e
  Suporte já respondem e linkam esses artigos. Não descrevem passos de
  instalação do produto nem prometem caminho de compra além do que a
  interface oferece (a renovação de atualizações é encaminhada à página
  Suporte, que é o canal real do painel).
- `docs/provenance.md`: a linha "a escrever" de `DOCS-03D` virou duas linhas
  com destino canônico e estado `conteúdo novo em 2026-09-08`, e um parágrafo
  novo registra a origem factual (ADR 0003 e painel em produção) para a
  revisão factual de `G-CONTENT`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos, lint
  limpo, 33 testes em 4 arquivos, build de 14 páginas com as duas novas
  (/licencas-e-downloads/licencas-e-prazos/ e
  /licencas-e-downloads/baixar-arquivos/), zero vulnerabilidades e política
  de install scripts PASS.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Nenhum commit ou
  push foi executado nesta sessão: as mudanças de `DOCS-03B`, `DOCS-03C` e
  `DOCS-03D` seguem no working tree, aguardando ordem do owner.

## Checkpoint de 2026-09-08: DOCS-03E

- Dois artigos novos na área `dominio-e-publicacao`:
  `dominio-e-publicacao/publique-seu-site-pela-primeira-vez.md` ("Publique seu
  site pela primeira vez") e `dominio-e-publicacao/conecte-seu-dominio.md`
  ("Conecte seu domínio com segurança"), ambos conteúdo novo, sem fonte
  semente. Os títulos e descrições são os mesmos dos cards de tutorial do
  painel ("Da revisão final ao site no ar, com a checklist de publicação" e
  "Passo a passo para apontar o domínio sem tirar o site do ar").
- Os fatos vêm da ADR 0007 do workspace Área de Clientes (cinco etapas, gate de
  lançamento por serviço, itens da etapa de publicação) e dos rótulos reais do
  painel em produção, conferidos no código do plugin e no catálogo pt_BR:
  telas de revisão (`Prepare seu site` com `Meu conteúdo está pronto`,
  `Revise e aprove` com `Aprovo o conteúdo`), tarefa `Aponte o seu domínio`
  com `Já apontei o domínio` e `Conferindo o site publicado`, caixa
  `Itens desta etapa` por serviço, formulário `Envie o acesso ao seu
  registrador` (dados criptografados, nunca por e-mail) e propagação de até
  48 horas com formulário de suporte como escape. Nada sobre a mecânica do
  DNS além do que o painel declara foi inventado: o valor do registro CNAME e
  as telas de cada registrador não são prometidos.
- Escopo deliberado: os artigos não repetem o que as áreas de Serviços,
  Suporte e Perguntas frequentes já respondem e linkam esses artigos. O artigo
  de domínio desambigua o domínio público do site dos **Sites conectados** da
  licença, que seguem na área de Licenças. O índice da área não mudou.
- `docs/provenance.md`: a linha "a escrever" de `DOCS-03E` virou duas linhas
  com destino canônico e estado `conteúdo novo em 2026-09-08`, e um parágrafo
  novo registra a origem factual (ADR 0007 e painel em produção) para a
  revisão factual de `G-CONTENT`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos, lint
  limpo, 33 testes em 4 arquivos, build de 16 páginas com as duas novas
  (/dominio-e-publicacao/publique-seu-site-pela-primeira-vez/ e
  /dominio-e-publicacao/conecte-seu-dominio/), zero vulnerabilidades e
  política de install scripts PASS. Os avisos de coleção i18n vazia e 404
  ausente continuam atribuídos a `DOCS-06`.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Após a sessão, o
  owner ordenou commit e push: o corpus `DOCS-03B` a `DOCS-03E` inteiro
  (artigos, proveniência, override de `sharp` e bookmarks) virou o commit
  `52020ad`, enviado ao remoto `pagelab/epico-site-docs` (branch `main`).

## Checkpoint de 2026-09-08: DOCS-04A

- Gerador puro `src/lib/search-index.mjs`: não importa nada de Astro, então o
  mesmo módulo alimenta o endpoint e a futura `/busca/` (`DOCS-04B`) e é
  testável sem build. Payload versão 1, determinístico (mesma entrada produz
  os mesmos bytes, sem carimbo de tempo), ordenado por URL, com chaves exatas
  `url`, `title`, `description`, `topic` e `lastReviewed`. Nenhum campo carrega
  corpo de artigo.
- Mapeamento slug → URL segue o acordo do `slugToParam` do Starlight (confirmado
  no fonte do vendor antes de codar): `''`/`index` → `/`, sufixo `/index`
  desaparece, `foo` → `/foo/`. Barreiras do gerador, todas falhando o build com
  mensagem própria: rascunho (`draft !== false`), URL hostil (dois-pontos,
  contrabarra ou protocolo-relativa), segmento fora do canônico ASCII, campos
  vazios ou de tipo errado, topic fora da allowlist de `topics.mjs`,
  `lastReviewed` fora do ISO real, slugs distintos resolvendo a MESMA URL
  (duplicado), PII (e-mail, caminho local, endereço local) em texto livre, teto
  de 200 entradas e teto de 256 KiB cobrado no serializador.
- Endpoint `src/pages/search-index.json.ts` com `prerender = true`: lê
  `getCollection('docs')`, converte `entry.id` → slug e `lastReviewed` → ISO e
  serve os bytes do `serializeSearchIndex`. Qualquer violação do gerador derruba
  o `astro build` (provado empíricamente: o erro estoura no prerender de
  `/search-index.json`).
- Lint de conteúdo: `draft: true` virou violação (`draft: true não pode entrar
  no acervo público`). O acervo não tem estado de rascunho publicado, e a
  barreira no gate é independente da barreira no build.
- Prova empírica com artigo real em rascunho: `lint-content.mjs` sai com exit 1
  E `astro build` sozinho também sai com exit 1, o que provou que drafts chegam
  à coleção em produção (não há filtro silencioso do Starlight na coleção).
  Duas camadas independentes, nenhuma deixa passar em silêncio. A primeira
  tentativa da mutação não alterou o arquivo (quoting do `sed`), foi flagrada
  pelo diff antes de qualquer conclusão e refeita com Node.
- Provas por mutação: 9 mutações (draft, duplicado, URL hostil, canônico,
  campo em branco, PII, teto de entradas, teto de bytes no gerador/serializador
  e rascunho no lint), cada uma com diff impresso, `node --check` antes de rodar
  e restauração por snapshot `cp` (nunca `git checkout`, arquivos ainda não
  commitados na hora da prova). Todas as 9 derrubaram os testes esperados.
- Suíte: 20 testes novos em `tests/search-index.test.ts` e 1 novo no
  `tests/lint-policy.test.ts` (54 testes em 5 arquivos). O primeiro rodou pegou
  um erro da expectativa do próprio teste (`primeiros-passos/index` resolve
  `/primeiros-passos/`, não `/primeiros-passos/index/`), não do gerador.
- Artefato real conferido: `dist/search-index.json` com 3.726 bytes, 15
  entradas em correspondência 1:1 com as 15 rotas HTML de docs (a 16ª página
  construída é o `404.html` do Starlight, corretamente fora do índice), sem
  corpo, sem chave extra.
- `npm run verify` verde com exit code 0 (Node `24.20.0` via nvm; a shell
  default traz Node 20, que o Astro 7 recusa): Astro Check sem diagnósticos,
  Content policy PASS, 54 testes, build de 16 páginas + `/search-index.json`,
  zero vulnerabilidades e política de install scripts PASS. Os avisos de
  coleção i18n vazia e 404 ausente continuam atribuídos a `DOCS-06`.
- Gate de aceite de conteúdo (`G-CONTENT`) não foi aberto. Commit da fatia
  `f127298`; bookmarks no commit imediatamente posterior.

## Checkpoint de 2026-09-08: DOCS-04B

- Página `/busca/` construída com o `StarlightPage` suportado (nenhum override
  de componente do Starlight). Prova empírica antes de codar: o `StarlightPage`
  valida o frontmatter com o schema estendido da coleção e exigia `topic`,
  `draft` e `lastReviewed`. Em vez de dar um `topic` fictício a uma página
  utilitária, o schema passou a TIpar os três campos como opcionais e a exigência
  editorial continua nas duas barreiras independentes que já existiam: o lint de
  conteúdo (presença, allowlist, `draft` booleano, data real) e o gerador do
  índice (que rejeita ausência e valor inválido no build). O desbloqueio também
  vale para o 404 custom de `DOCS-06`, que enfrentaria o mesmo conflito.
- Consumidor validador no mesmo módulo puro do produtor:
  `validateSearchIndexPayload` em `src/lib/search-index.mjs` aplica as barreiras
  do contrato no payload recebido no browser (entrada remota não confiável).
  Estrutura inválida (não objeto, chaves fora do contrato, version, entries não
  lista, teto de 200) rejeita o payload inteiro e a busca degrada para navegação
  manual. Entrada individualmente inválida (URL hostil ou não canônica, campo
  vazio, PII, topic fora da allowlist, data impossível, chave extra ou faltando)
  é descartada e contada. Payload não vazio onde nenhuma entrada sobra válida é
  tratado como comprometido e rejeitado.
- Teto por campo novo e simétrico: 500 caracteres para title e description,
  cobrado no gerador (falha o build) e no validador (descarta a entrada), para
  um campo gigante não estourar o layout de resultados mesmo dentro do teto
  total de 256 KiB. O teste antigo do teto de bytes foi reescrito para estourar
  os bytes com 200 entradas válidas no limite por campo, e não com um campo
  gigante que agora o gerador recusa antes.
- Cliente puro `src/lib/search-client.mjs`: fetch injetável (testável sem
  browser) com timeout por `AbortController` de 5 s, teto de caracteres do
  corpo recebido (conservador: bytes UTF-8 são sempre maiores ou iguais aos
  caracteres UTF-16), URL obrigatoriamente caminho interno (rejeita `https://`,
  protocolo-relativa e relativa antes de chamar fetch) e payload revalidado.
  O filtro é literal (substring, sem regex), com normalização NFD sem acentos,
  AND de tokens (teto de 12), pontuação por ocorrência (título 4, descrição 2,
  área 1, bônus de título completo) e desempate alfabético por URL para ser
  determinístico. Teto de 30 resultados por consulta.
- `/busca/` estática e acessível: a navegação manual pelas seis áreas vem no
  HTML estático e é a degradação garantida sem JavaScript (o bloco de busca
  nasce `hidden` e só aparece com script). O input fica desabilitado até o
  índice chegar. Deep-link `?q=` preenche a consulta, `history.replaceState`
  mantém a URL sincronizada, o status usa `aria-live` e a contagem de
  resultados é anunciada. Todo render usa `createElement`, `textContent` e
  `setAttribute` com URLs já validadas: nenhum `innerHTML`.
- Descoberta sem override: link "Busca" no fim da sidebar via config, fora de
  `topics.mjs` (não é área editorial). A home usa `template: splash` e o 404
  nativo não renderiza sidebar, então o link aparece nas 15 páginas internas e
  na própria `/busca/`.
- Quatro erros de tipo do `astro check` corrigidos: o narrowing de
  `instanceof` não é preservado nas closures do script da página (wiring movido
  para `setupBusca` com parâmetros tipados) e o endpoint escoa os campos agora
  opcionais como valores inválidos para o gerador rejeitar com a mensagem
  editorial (fail-loud preservado).
- Suíte: 55 testes novos (109 em 6 arquivos). Payload malformado (não objeto,
  chaves extras, version, entries, JSON quebrado), URL hostil (`javascript:`,
  protocolo-relativa, `https`, travessia, contrabarra, segmentos vazios),
  timeout (fake timers), caracteres especiais na consulta (metacaracteres de
  regex são literais, emoji, aspas), falha de rede, resposta não ok, corpo
  acima do teto, AND de tokens, normalização de acento, determinismo e tetos.
- Dez provas por mutação com snapshot `cp`, `node --check` e restauração
  conferida. Nove na bateria (chaves exatas, teto por campo, version, teto de
  bytes do fetch, timeout, normalização, teto de resultados, AND de tokens e
  validação canônica de URL, que derrubou 5 testes). A décima revelou que o
  check de `:`/`..` em `entryUrlViolations` é redundante por construção com a
  barreira canônica de segmentos (nenhum teste depende dele sozinho): a
  redundância foi mantida como defesa em profundidade e registrada aqui.
- Artefato conferido: build de 17 páginas com `/busca/`, `dist/search-index.json`
  inalterado (15 entradas, 3.726 bytes, version 1), bundle da página com
  validador, timeout e normalização embutidos e sem `innerHTML`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos,
  Content policy PASS, 109 testes, build de 17 páginas, zero vulnerabilidades e
  política de install scripts PASS. Gates `G-CONTENT`, `G-VISUAL` e
  `G-CLOUDFLARE` não abertos. QA interativo no browser (debounce, `?q=`,
  leitor de tela) pertence ao `DOCS-07` e ao `G-VISUAL`.
- Após a sessão, o owner ordenou commit e push e emitiu regra durável:
  commit e push ao fim de cada sessão deste repositório dispensam ordem
  específica (registrada em `STATE.md` §"Decisões confirmadas"). A fatia
  virou o commit `3e9ddc5`, enviado ao remoto `pagelab/epico-site-docs`
  (branch `main`) junto com os bookmarks.

## Checkpoint de 2026-09-08: DOCS-04C

- Bateria adversarial aberta com sondas empíricas contra o código entregue em
  04A/04B, antes de qualquer mudança. Três lacunas reais confirmadas: o
  validador aceitava URL duplicada no payload recebido (renderizava resultados
  repetidos, quebrando a simetria com o gerador); o timeout de 5 s cobria só o
  handshake do fetch, então um servidor que respondesse headers e travasse a
  transferência deixava `response.text()` pendente para sempre (provado: a
  promise não resolvia após 600 ms); e não havia rejeição antecipada por
  `Content-Length` declarado acima do teto, lendo o corpo inteiro antes do
  corte. Duas sondas já estavam cobertas pelo código e só não tinham teste
  permanente: `version` como string `'1'` e url `'//'`.
- Endurecimento do consumidor (`search-client.mjs`): o cronômetro do
  `AbortController` agora cobre o handshake E a leitura do corpo, com o abort
  durante a transferência mapeado para a mesma mensagem de timeout (no
  browser, abortar o sinal rejeita a leitura pendente); `Content-Length`
  numérico acima do teto rejeita a resposta antes de ler o corpo (header
  ausente ou não numérico não bloqueia, e o teto pós-leitura permanece); as
  mensagens de erro próprias da busca atravessam o mapeamento sem rewrapping.
- Endurecimento do contrato (`search-index.mjs`): `findPii` exportado (a
  suíte escaneia os bytes reais com os mesmos padrões que barram campos);
  URL repetida no payload recebido é descartada com a primeira ocorrência
  vencendo e contagem em `discarded`; url com segmento FINAL `index` é
  rejeitada no consumidor (slug `area/index` sempre resolve `/area/`, então
  `/area/index/` nunca é rota canônica); e o gerador passou a validar a URL
  já RESOLVIDA com a mesma barreira do consumidor, tornando a simetria
  produtor → consumidor estrutural: nenhum índice gerado pode ser descartado
  pelo validador que o consome.
- Suíte permanente nova `tests/search-adversarial.test.ts` (15 testes), sobre
  o artefato real derivado da única autoridade editorial (`src/content/docs/`,
  lido por parser mínimo do frontmatter plano que o acervo usa): 1:1 entre
  arquivos e entradas dentro dos tetos, toda URL mapeia de volta a um arquivo
  real, cada entrada reproduz exatamente o frontmatter (nenhum corpo de
  artigo viaja, confirmado também pela ausência de toda linha de corpo com 40+
  caracteres nos bytes servidos), round-trip 100% pelo contrato do consumidor
  e varredura de PII nos bytes. Bateria exaustiva de truncagem: TODOS os
  prefixos próprios do artefato real são rejeitados (JSON quebrado ou payload
  fora do contrato), mais corte em byte no meio de caractere acentuado. O
  subconjunto sintético válido é aceito e documentado como limite da defesa:
  o contrato garante entrada individualmente segura, não completude do
  acervo (completude exigiria assinatura, ausente no payload versão 1; a
  integridade do transporte é dever de same-origin + HTTPS). Sondas
  estruturais: `__proto__` e `constructor` como chaves próprias via
  `JSON.parse` caem na assinatura de chaves, teto de entradas inclusivo no
  consumidor e no produtor, duplicatas e segmento `index` nas duas pontas.
  Tempo real no teto: pipeline completo com 200 entradas (corpus real +
  preenchimento sintético dentro dos tetos) valida, filtra no teto de 30 e
  digere consultas patológicas (token de 10 mil caracteres, 40 tokens,
  apenas combining marks) em tempo interativo, com sonda de ausência de
  retrocesso quadrático (< 1 s para a bateria inteira, registrada como sonda,
  não como gate de performance).
- `tests/search-client.test.ts` ganhou 5 testes: resposta não ok em 404/500,
  abort quando o corpo trava depois dos headers (fake timers com fake fiel ao
  browser, que rejeita a leitura no abort) e os três caminhos de
  `Content-Length` (acima do teto sem ler o corpo, dentro do teto, não
  numérico ignorado). 129 testes em 7 arquivos.
- Doze provas por mutação, seis nas barreiras novas (dedupe de URL, timeout do
  corpo, precheck de Content-Length, segmento `index` no consumidor, simetria
  do produtor, `findPii`) e seis em barreiras de 04A/04B ainda não mutadas
  (teto de entradas do validador, regra de todas-inválidas, allowlist de topic
  no validador, `isRealDate`, `response.ok`, assinatura de chaves da entrada).
  Cada mutação com snapshot `cp`, `node --check`, suíte alvo derrubada e
  restauração conferida por checksum. As doze derrubaram testes.
- Sondas HTTP contra o endpoint de verdade (`astro preview` sobre build novo;
  o preview binda em IPv6 `::1`, `127.0.0.1` recusa conexão): `/search-index.json`
  responde 200 com `Content-Type: application/json` e corpo idêntico byte a
  byte ao `dist/search-index.json`; `Range: bytes=0-99` devolve 206 parcial e o
  consumidor rejeita o fragmento; truncagem simulada da transferência em três
  pontos rejeitada; `/busca/` servida com o bloco de busca nascendo `hidden`,
  os seis links de área no HTML estático e nenhum `innerHTML`; o chunk do
  cliente (`busca.astro_astro_type_script...js`) contém timeout, tetos,
  contrato do payload, normalização e barreira de URL interna, sem
  `innerHTML`. Duas ressalvas honestas do dia: a primeira rodada da sonda de
  bundle inspecionou o chunk errado (`page.Dwipeu-R.js`, do Starlight) e foi
  corrigida a SONDA, não o produto; `innerHTML` existe no `ui-core` do
  Starlight (vendor, fora do cliente de busca).
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos,
  Content policy PASS, 129 testes em 7 arquivos, build de 17 páginas +
  `/search-index.json` (15 entradas, 3.726 bytes), zero vulnerabilidades e
  política de install scripts PASS. Gates `G-CONTENT`, `G-VISUAL` e
  `G-CLOUDFLARE` não abertos; QA interativo no browser permanece em
  `DOCS-07`/`G-VISUAL`. Commit e push ao fim da sessão cobertos pela
  autorização durável do owner.

## Checkpoint de 2026-09-08: DOCS-05

- Tema próprio em `src/styles/theme.css`, servido por `customCss`: apenas
  variáveis públicas `--sl-*`, nenhum override de componente e nenhum import
  do `tokens.css` do painel. Os seletores espelham a estrutura do tema do
  Starlight 0.42 lida no vendor (`props.css`): dark é o bloco padrão em
  `:root, ::backdrop` e o claro sobrescreve em
  `:root[data-theme='light'], [data-theme='light'] ::backdrop`, então as duas
  paletas ficam completas por construção. Neutros derivados no hue 229 (do
  navy de marca `#0a1552`, hue 230), acentos com valores exatos da escala
  azul de marca (blue-300 `#a9b9f9` e blue-400 `#8098f6` no dark, blue-700
  `#2844c6` no claro). A única regra em elemento nativo aplica Cal Sans peso
  600 em `h1` a `h6`: o Starlight 0.42 não expõe variável pública de fonte de
  título (conferido no `props.css` do vendor) e o CSS do usuário entra sem
  camada e importado primeiro, ordem documentada no próprio `Page.astro`.
- Duas fontes locais e só elas: `CalSans-SemiBold.woff2` e
  `Outfit-Variable.woff2` copiados da origem canônica `Design/Fontes/`, com
  SHA-256 idêntico byte a byte às cópias do painel (confirmação de que as
  superfícies servem a mesma fonte). Os textos OFL 1.1 acompanham os WOFF2
  em `public/fonts/` porque o site público redistribui os arquivos.
  Proveniência, upstream, licença e SHA-256 dos quatro arquivos registrados
  em `docs/fonts.md`, guardados por teste. `@font-face` com
  `font-display: swap` e preload das duas fontes via hook público `head`
  (forma de array do 0.42; a primeira tentativa com função foi recusada pelo
  schema do plugin, prova empírica da superfície suportada).
- Gate de contraste permanente `scripts/check-theme-contrast.mjs` dentro do
  `verify`: lê o `theme.css`, resolve as cadeias de `var()` com a herança
  real (bloco claro herda o dark, defaults públicos do vendor completam o
  que o tema não repete, como `--sl-color-bg` apontando para o black) e
  mede WCAG 2.1 para 9 pares essenciais nas duas paletas: corpo, títulos,
  links, botão, navegação, sidebar, secundário da sidebar, código inline
  (mínimo 4.5) e anel de foco (mínimo 3). Os 18 valores medidos passam com
  folga, pior caso 5.12:1.
- Medições exigidas antes do gate visual, com `scripts/measure-theme.mjs`
  (Chrome 153 headless via CDP sobre WebSocket nativo do Node, zero
  dependências novas; ferramenta de sessão documentada, fora do `verify`):
  LCP desktop 1280x800 de 1.488 ms na home (primeira navegação a frio,
  título H1 como elemento LCP) e 0,6 s ou menos nas demais; LCP mobile
  390x844 @3x com CPU 4x e Fast 3G entre 0,36 e 0,58 s; foco e teclado com
  seis Tabs reais pelo CDP, todos os elementos focados com contorno visível;
  reduced motion com zero elementos animados e `scroll-behavior: auto` (a
  única animação do vendor já nasce guardada por `no-preference`); mobile
  sem scroll horizontal; e as duas paletas pintadas de verdade no browser
  (dark fundo `rgb(19, 22, 32)`, light fundo branco, `h1` com Cal Sans em
  ambas, fontes carregadas com iniciador `link` do preload).
- Achado real das medições, corrigido na mesma sessão: a `/busca/` desktop
  media CLS 0.0701 porque o script bundled revelava o bloco de busca depois
  da primeira pintura e empurrava a seção de áreas para baixo (no mobile o
  conteúdo empurrado ficava abaixo da dobra, por isso CLS 0). Correção sem
  quebrar o contrato sem JavaScript: script inline síncrono imediatamente
  após o bloco remove o `hidden` antes de a seção seguinte ser parseada, o
  bloco continua nascendo `hidden` no HTML servido (conferido no dist) e a
  revelação no script bundled ficou como defesa em profundidade. Teste de
  regressão guarda a ordem revelação antes da seção de áreas. CLS medido
  0.0000 em todas as páginas, nos dois cenários, após a correção.
- Doze provas por mutação com snapshot, `node --check` quando sintaxe
  aplicável e restauração por checksum: byte extra no WOFF2 (derruba o
  teste de hash), terceiro WOFF2, propriedade fora de `--sl-*`, seletor de
  classe, URL de fonte externa, `components:` no config, preload removido,
  corpo claro sem AA, alias do vendor removido (a primeira tentativa gerou
  erro de sintaxe e foi refeita de forma válida: dez pares caem como
  variável ausente), secundário da sidebar claro, accent-high do dark e
  revelação movida para depois da seção. Todas derrubaram a barreira alvo.
- Limpeza dos três diagnósticos ts(6133) que o `astro check` passou a
  listar: dois nos scripts novos e um import órfão em
  `tests/search-index.test.ts` remanescente da reescrita do teste de bytes
  no DOCS-04C.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos,
  Content policy PASS, contraste do tema PASS com os 18 pares, 138 testes
  em 8 arquivos (9 novos em `tests/theme.test.ts`), build de 17 páginas,
  zero vulnerabilidades e política de install scripts PASS. Gates
  `G-CONTENT`, `G-VISUAL` e `G-CLOUDFLARE` não abertos: QA interativo no
  browser (leitor de tela, ToC, sidebar, dark mode percebido) permanece em
  `DOCS-07` e no `G-VISUAL`. Commit e push ao fim da sessão cobertos pela
  autorização durável do owner.

## Checkpoint de 2026-09-09: DOCS-06

- `public/_headers` (copiado ao `dist/` pelo build, 4 regras parseadas pelo
  wrangler): regra global `/*` com CSP `default-src 'self'` e `script-src`
  cobrindo os DEZ scripts inline servidos (do Starlight e o revelador da
  `/busca/`) por hash SHA-256 do conteúdo exato entre tags, sem
  `unsafe-inline` nem `unsafe-eval`; `style-src 'self' 'unsafe-inline'`
  pelos atributos `style=` do vendor e pelo estilo scoped da `/busca/`
  (estilos não executam código); `img-src 'self' data:` porque o vendor
  injeta ícones SVG como data URI em `<img>` em runtime (achado da sonda
  Chrome, invisível ao grep do HTML estático; SVG em img é sanitizado pelo
  browser); `font-src`, `connect-src` e `worker-src` exatamente `'self'`
  (pagefind-worker e fetches do índice são same-origin); `object-src 'none'`,
  `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`; mais
  `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
  `Referrer-Policy: strict-origin-when-cross-origin`,
  `Permissions-Policy` e HSTS. Headers de segurança existem SÓ na regra
  global: regra mais específica com o mesmo header teria os valores unidos
  por vírgula pelo Cloudflare. `/_astro/*` recebe apenas
  `Cache-Control: immutable` (assets com hash no nome). `noindex` da origem
  `workers.dev` nas DUAS formas de URL (`https://:script.:account.workers.dev/*`
  de produção e `https://:version.:script.:account.workers.dev/*` de preview
  de versão, padrão da doc oficial de static assets): o custom domain não
  casa regra com host e permanece indexável. O `_headers` não usa
  comentários porque a doc de static assets só documenta comentários em
  `_redirects`.
- `public/robots.txt`: `User-agent: *`, `Allow: /` e
  `Sitemap: https://docs.epico.site/sitemap-index.xml`. Política pública de
  uso declarada no `llms.txt` via `details` do plugin (lugar canônico do
  llmstxt.org): uso livre para busca, citação, grounding e treinamento, com
  citação apontando o endereço original. O 404 utilitário ficou fora dos
  `llms*.txt` (`exclude` do plugin).
- `wrangler.jsonc` em JSON puro (sem comentários, parseável pelo gate):
  `assets.directory ./dist`, `html_handling auto-trailing-slash` explícito
  (canônico do acervo), `not_found_handling 404-page` (404 real, sem SPA
  fallback), `compatibility_date` fixa em `2026-09-07` (a data do workerd
  instalado, verificável localmente), sem `main` e sem `run_worker_first`:
  respostas de Worker não recebem os `_headers`. Nome `epico-site-docs`.
  Nenhum deploy, conta ou DNS foi tocado: o arquivo é só a configuração
  estática exigida pelo task.
- 404 custom em `src/content/docs/404.md` (título, descrição e três
  caminhos: início, busca, sidebar), gerado como `dist/404.html`. Página
  utilitária: o endpoint do índice exclui `entry.id === '404'` (não é
  resultado de busca), o teste adversarial aplica a mesma exclusão no
  corpus e o lint de conteúdo passou a tratar `404.md` com frontmatter
  obrigatório reduzido (title e description), mantendo topic/lastReviewed
  válidos quando presentes e proibindo `draft: true` (o Starlight filtraria
  o 404 custom e o build cairia no nativo em silêncio). Os DOIS avisos de
  build atribuídos a esta fatia foram resolvidos: `Entry docs → 404 was
  not found` sumiu com o arquivo, e o da coleção i18n vazia sumiu com a
  coleção `i18n` declarada no `content.config.ts` (loader/schema do
  Starlight) mais `src/content/i18n/pt-br.json` materializando o ponto de
  override documentado (a UI pt-BR já vem traduzida no pacote).
- Gate permanente `scripts/check-publishing.mjs` no `verify`, depois do
  build: confere `_headers` idêntico em `public/` e `dist/`, formato válido
  (blocos, separador, teto de regras e de 2000 caracteres por linha), CSP
  com o conjunto EXATO de hashes dos scripts inline de TODAS as páginas do
  dist (nem faltando, nem órfão), diretivas obrigatórias com valores
  exatos, headers de segurança só na global, noindex em workers.dev nas
  duas formas e em nenhum outro lugar, `immutable` em `/_astro/*`,
  robots com Allow/Sitemap e sem `Disallow: /`, sitemap-index apontando o
  `sitemap-0.xml` do site canônico lido do `astro.config.mjs` e toda URL
  do sitemap mapeando a um `index.html` real do dist, 404 servido igual ao
  custom e ausente do `search-index.json`, `llms*.txt` presentes com as
  quatro palavras da política (busca, citação, grounding, treinamento) e
  `wrangler.jsonc` íntegro (404-page, sem SPA, sem `main`, data fixa).
  Módulo importável como o lint de conteúdo.
- Suíte: 29 testes novos (167 em 9 arquivos): 25 em
  `tests/publishing.test.ts` (funções puras do parse/CSP/hash/host mais
  fixture válida em tmpdir e 19 mutações de fixture, cada uma esperando a
  violação específica) e 4 em `tests/lint-policy.test.ts` cobrindo o 404
  utilitário (frontmatter reduzido, rascunho proibido, campos presentes
  validados).
- Sondas HTTP contra o `wrangler dev` local (nenhum deploy): as 4 regras
  foram parseadas sem erro; a home serve CSP completa e os headers de
  segurança sem `X-Robots-Tag`; `Host: epico-site-docs.pagelab.workers.dev`
  e `Host: abc123.epico-site-docs.pagelab.workers.dev` recebem
  `X-Robots-Tag: noindex`; `Host: docs.epico.site` não recebe (custom
  domain indexável); rota inexistente responde 404 real com o corpo do 404
  custom; `/_astro/*.js` serve `Cache-Control immutable`;
  `robots.txt`, `sitemap-index.xml`, `sitemap-0.xml`, `llms*.txt`,
  `search-index.json`, WOFF2 e `pagefind.js` respondem 200 com
  content-type correto; `/busca` sem barra redireciona para `/busca/`.
- Sonda Chrome headless via CDP (ferramenta de sessão
  `scripts/probe-csp.mjs`, fora do `verify` como o `measure-theme.mjs`)
  contra o wrangler dev com headers reais: zero violações de CSP nas
  páginas navegadas, `StarlightThemeProvider` executando (script inline
  autorizado por hash), ToC presente, `/busca/` com o bloco revelado pelo
  script inline, índice buscado e input habilitado, e sonda negativa com
  um script inline hostil injetado por DOM BLOQUEADO pela CSP (a política
  está efetiva, não sendo ignorada). Duas ressavas honestas da sonda,
  corrigidas nela e não no produto: o seletor do ToC estava errado
  (`mobile-table-of-contents` em vez de `starlight-toc`/
  `mobile-starlight-toc`) e o `Runtime.evaluate` da sonda negativa
  precisou de `awaitPromise` para ler a Promise.
- Quinze provas por mutação com snapshot `cp` e restauração por checksum:
  hash removido, hash órfão, `unsafe-inline`, noindex global, regras
  workers.dev removidas, SPA fallback, `main` no wrangler, `Disallow: /`,
  robots sem Sitemap, 404 genérico, URL fantasma no sitemap, llms sem
  política, 404 no índice, `dist/_headers` divergente e cache sem
  immutable. Todas derrubaram o gate com a violação alvo.
- `.wrangler/` (estado local do wrangler dev) adicionado ao `.gitignore`.
- `npm run verify` verde com exit code 0: Astro Check sem diagnósticos nem
  avisos (i18n e 404 resolvidos), Content policy PASS, contraste PASS,
  167 testes em 9 arquivos, build de 17 páginas (acervo + `/busca/` + 404
  custom) + `/search-index.json` (15 entradas, 404 fora), zero
  vulnerabilidades, Static publishing PASS e política de install scripts
  PASS. Gates `G-CONTENT`, `G-VISUAL` e `G-CLOUDFLARE` não abertos:
  nenhum deploy, preview, DNS ou mudança de conta foi executado. Commit e
  push ao fim da sessão cobertos pela autorização durável do owner.

## Checkpoint de 2026-09-09: DOCS-07

- `npm ci` em árvore de verdade limpa (`node_modules`, `dist` e `.astro`
  removidos antes): 519 pacotes, zero vulnerabilidades, sem avisos de
  install scripts. `npm run verify` com exit code 0 antes e depois da
  correção da sessão: Astro Check sem diagnósticos nem avisos, Content
  policy PASS, contraste do tema PASS, build de 17 páginas +
  `/search-index.json`, Static publishing PASS, `npm audit` limpo e política
  de install scripts PASS.
- Inspeção dos artefatos construídos: Pagefind 1.5.2 com idioma `pt-br`,
  16 páginas indexadas (o 404 fora) e 16 fragments; `/busca/` com o bloco
  de busca nascendo `hidden` e as seis áreas no HTML estático; `404.html`
  com título e caminhos de saída; `_headers` com CSP de 10 hashes, headers
  de segurança só na global, `immutable` em `/_astro/*` e `noindex` apenas
  nas duas formas `workers.dev`; `robots.txt` com Allow e Sitemap;
  `sitemap-0.xml` com as 16 URLs canônicas; `llms.txt`/`-full`/`-small`
  com a política das quatro palavras; WOFF2 e OFL servidos.
- QA interativo com a ferramenta de sessão `scripts/qa-interactive.mjs`
  (Chrome headless via CDP com eventos de teclado e mouse reais, na mesma
  família do `measure-theme.mjs`; fora do `verify`), contra o `wrangler dev`
  local servindo o `dist/` com os headers reais: home dark com skip link
  "Pular para o conteúdo"; sidebar com os seis grupos corretos e link
  Busca; ToC desktop com as 7 âncoras (1 `#_top` + 6 seções) em
  correspondência exata e ToC mobile como `details`; deep-link
  `/busca/?q=dominio` com consulta preenchida, 4 resultados, URL preservada
  e status anunciado; debounce provado com digitação real (7 teclas a
  80 ms geram UMA única leva de render, 152 a 156 ms depois da última
  tecla); submit por Enter renderiza imediatamente (delta 0 ms); tema
  percebido trocando de verdade (fundo branco, `starlight-theme=light`,
  sobrevivendo a reload); acessibilidade estrutural limpa (landmarks
  header/nav/aside/main/footer, h1 único, zero botões sem nome, zero
  imagens sem alt, zero links sem texto, label ligado ao input,
  `role=status` com `aria-live=polite` anunciando a contagem); 404 custom
  renderizado; mobile 390 px sem overflow horizontal com ToC colapsado.
  Onze screenshots tirados e inspecionados visualmente (home dark, sidebar,
  ToC, busca com deep-link, debounce, light, anúncio, modal, 404, mobile).
- Achado real do QA, corrigido na sessão: o modal de busca do Starlight
  (Pagefind) estava quebrado pela CSP. Sonda com coleta de console pegou
  `WebAssembly.instantiate(): ... violates the following Content Security
  policy directive because 'unsafe-eval'`: sem `wasm-unsafe-eval` em
  `script-src`, o WASM do Pagefind não compila e o modal fica preso em
  "Searching". A sonda Chrome do `DOCS-06` navegava páginas e testava a
  `/busca/` (cliente próprio), mas nunca abriu o modal do Pagefind, por
  isso a lacuna passou. Correção: `'wasm-unsafe-eval'` em `script-src` no
  `public/_headers` (token estrito que autoriza só WebAssembly, não eval
  de JavaScript; `unsafe-eval` continua proibido), gate
  `check-publishing.mjs` passou a EXIGIR o token com mensagem própria
  (remoção futura derruba o gate) e a suíte ganhou o teste da mutação
  (168 testes em 9 arquivos). Prova por mutação: remover o token derruba o
  gate com a violação alvo (e a barreira de divergência dist/fonte);
  restauração por checksum; re-sonda empírica do modal com "8 results for
  dominio", 5 resultados renderizados e zero erros de console.
- Ressalvas honestas do QA: as mensagens da UI do Pagefind aparecem em
  inglês ("8 results for dominio") e a decisão de localizar é do owner no
  `G-VISUAL`; a troca de tema foi exercitada disparando o mesmo evento
  `change` que o teclado dispararia, porque o Chrome headless não processa
  popup de select nativo com eventos CDP sintéticos (provado em sonda: nem
  o foco permanece no select) — as duas paletas, a persistência e o reload
  foram verificados de verdade; leitor de tela real (VoiceOver) permanece
  verificação humana do `G-VISUAL`, com o QA local cobrindo a base
  estrutural que ele consome.
- Preview de plantão para o owner revisar: `wrangler dev` servindo o
  `dist/` com os headers reais em `http://localhost:8787/` (comando
  `npx wrangler dev --port 8787`; o `astro preview` não aplica os
  `_headers`). QA não é aceite: `G-CONTENT` e `G-VISUAL` seguem
  bloqueados até a revisão do owner e `G-CLOUDFLARE` segue fechado.
  Nenhum deploy, DNS ou mudança de conta foi executado. Commit e push ao
  fim da sessão cobertos pela autorização durável do owner.

## Checkpoint de 2026-09-09: primeira passagem de G-VISUAL/G-CONTENT

- Primeira passagem pedida pelo owner aplicada localmente, sem promover os
  gates humanos: o cabeçalho usa o SVG fornecido num override pontual de
  `SiteTitle`, único seam que mantém os dois paths inline e recoloríveis,
  com o título textual preservado como nome acessível; headings e links
  receberam os ajustes tipográficos; sidebar, Pagefind, botões e superfícies
  receberam os refinamentos literais do feedback.
- Os quatro trechos indicados no FAQ perderam somente o negrito, sem mudança
  de texto, ordem, links ou conteúdo factual.
- As cores compartilhadas foram declaradas como tokens locais responsivos,
  sem importar `tokens.css`: light usa os valores literais indicados pelo
  owner e dark usa os equivalentes vigentes do design system da Área de
  Clientes. O logo segue os tokens canônicos do painel: largura renderizada
  164 px, `max-width: 165px`, wordmark `#3d4b51` e mark `#2135dd` no light,
  ambos `#ffffff` no dark, sem filtro. Inspeção no browser confirmou os cinco
  valores computados e cobriu desktop dark/light, sidebar e pill ativo,
  Pagefind com resultados e mobile 390 px. Por correção posterior do owner,
  o diálogo do Pagefind usa o mesmo token responsivo de fundo da sidebar,
  `--epico-sidebar-background`, em vez do rosa claro de navegação ativa. O
  scrollbar da sidebar também ganhou tokens próprios por tema: trilha igual
  à superfície e sem borda, thumb dessaturado `#e8eefb` no light e equivalente
  neutro `#2c3240` no dark.
  No breakpoint a partir de 50 rem, `.large` passou a usar
  `var(--sl-text-sm)`, conforme o ajuste tipográfico literal do owner.
  O brand strip canônico de 5 px foi adaptado ao Starlight somente no header,
  via token local de espessura e `--epico-color-action-primary` responsivo.
  Os ícones do seletor de tema usam `0.9em`; o `select` ganhou largura e
  paddings calculados pelos tokens públicos do componente, deixando “Escuro”
  visível por inteiro. O hero passou a renderizar o asset local
  `src/assets/hero-image.webp` à direita da stack, com alt descritivo e grid
  desktop ajustado de `7fr 4fr` para `6fr 5fr`. Após o owner identificar o
  corte do preset `400 × 400` do Starlight, um override pontual de `Hero`
  passou a usar os metadados intrínsecos `609 × 306` e largura responsiva,
  preservando a imagem inteira.
  `--sl-color-hairline-light` passou a referenciar `--sl-color-gray-5` nas
  duas paletas, conforme a correção literal do owner.
- O owner removeu a superfície rosa do item ativo da sidebar. O link passou a
  ter padding uniforme de `.6em` e raio de 5 px. Os tokens semânticos apontam
  para `--epico-color-action-primary` no texto e `--sl-color-black` no fundo:
  no light, `#3253e8` sobre branco; no dark, `#8098f6` sobre a própria
  superfície escura da sidebar. A inspeção no browser confirmou os valores
  computados, o padding de 9,6 px nos quatro lados e o raio de 5 px nas duas
  paletas. O gate de contraste agora passa com 5,94:1 no light e 6,65:1 no
  dark.
- Próximo passo verificável: devolver o preview para o owner continuar os
  aceites humanos `G-VISUAL` e `G-CONTENT`. Nenhum commit ou push foi feito
  durante esta iteração visual.
- O hero manteve `src/assets/hero-image.webp` por correção direta do owner,
  com metadados intrínsecos `609 × 306`; o grid `6fr 5fr` passou para o
  próprio override de `Hero`, removendo a duplicação no CSS global. O botão
  minimal compartilha o mesmo token de padding do botão primário nos dois
  breakpoints; o browser confirmou `7 px × 18 px` em ambos no viewport móvel.
- Dois atalhos foram adicionados depois do parágrafo introdutório da home com
  a estrutura `summary-grid`/`summary-card` da página Início do painel:
  eyebrow, footer, título e ícone de saída. Os tokens locais reproduzem as
  superfícies, bordas, tipografia, raio, espaçamento e hover do painel em
  light e dark sem importar `tokens.css`. Hover real no browser confirmou
  ação azul, borda azul, elevação de 2 px e sombra no light; no dark, a
  elevação e a cor permanecem, com sombra desativada como no painel.
- O seam público `SocialIcons` recebeu override local para os dois links do
  header e do menu móvel: Área de clientes usa o SVG de entrada fornecido e
  Épico Site usa o SVG de foguete fornecido. Os dois usam `currentColor`, sem
  media query própria, e `--sl-icon-size: 1.2em`; o browser confirmou 19,2 px
  e cores resolvidas pelas paletas do Starlight. O gate de contraste ganhou
  título, eyebrow, hover e ícone dos cards e passa nos 32 pares medidos.
- Durante o gate final, o registro npm passou a reportar a vulnerabilidade
  `GHSA-7w5x-hrqm-74c2` no `smol-toml@1.7.0` fixado pela versão corrente de
  `markdownlint-cli2`. O downgrade destrutivo sugerido por `npm audit fix
  --force` não foi usado; override exato para `smol-toml@1.8.0`, versão já
  consumida por Astro, removeu a cópia vulnerável e ganhou contrato na suíte.
  `npm run verify` voltou a exit 0: 172 testes, 32 pares de contraste, build
  de 17 páginas, publicação estática PASS, zero vulnerabilidades e install
  scripts PASS.
- A escala de headings foi reduzida para os degraus móveis do Starlight em
  todos os viewports: H1 `4xl`, H2 `3xl`, H3 `2xl` e H4 `xl`. O literal
  `--sl-text-1xl` indicado pelo owner não existe no Starlight 0.42; foi usado
  o token nativo equivalente `--sl-text-xl`, evitando uma referência sem
  resolução. O browser confirmou 35, 29, 24 e 20 px nas duas paletas.
- O efeito espacial do `epico.site` foi adaptado ao pseudo-elemento inferior do
  `body` com o asset local `src/assets/outer-space.webp` (2048 × 1153,
  SHA-256 `d15fd91727da2471e5e428dfdf6c8d2a08e33f95a62e812efee5cbe9b3ab1936`).
  A imagem só é carregada a partir de 769 px e mantém a CSP `img-src 'self'`.
  O overlay inferior usa altura de 40 em, máscara para o topo e z-index
  negativo; tokens de tema preservam `color`/opacidade 1 no light e
  `screen`/opacidade 0,7 no dark, conforme a implementação canônica. No
  viewport móvel, o browser confirmou ausência de download da imagem e os
  demais valores computados por tema.
- O primeiro parágrafo de cada bloco `.sl-markdown-content` passou a usar
  `text-align: center`, conforme o ajuste literal do owner.
- As capturas do owner revelaram que os pseudos espaciais com `70em`
  ultrapassavam o conteúdo curto da home e aumentavam o `scrollHeight`.
  A altura foi reduzida para `40em`; `isolation: isolate` foi removido para
  recuperar no light o mesmo contexto de composição `mix-blend-mode: color`
  observado no `epico.site`. Os `summary-card` passaram a ter fundo
  transparente e o gate de contraste mede seu texto contra o fundo real da
  página.
- O overlay espacial foi escopado a `body:has(.hero)`, marcador exclusivo da
  homepage. Nenhuma rota editorial sem hero recebe os pseudos ou solicita o
  asset `outer-space.webp`.
- A borda dos `summary-card` usa `var(--sl-color-gray-3)` no dark e
  `var(--sl-color-gray-5)` no light. O `body::before` foi removido por completo
  para a homepage curta, mantendo somente o overlay inferior `body::after`.
- Ao fim da primeira rodada de revisão no preview, o owner autorizou commit e
  push. `npm run verify` rodou verde na sessão (exit 0, 173 testes em 9
  arquivos, 32 pares de contraste, build de 17 páginas, publicação estática
  PASS, zero vulnerabilidades) e a árvore foi commitada e enviada para
  `origin/main`. Os gates `G-CONTENT` e `G-VISUAL` seguem em aberto até os
  aceites explícitos do owner; correções adicionais apontadas na revisão
  entrarão como commit próprio.

## Checkpoint de 2026-09-10: aceites humanos e definição do G-CLOUDFLARE

- O owner aceitou `G-CONTENT` e `G-VISUAL` em 2026-09-10 ("accepted/verdes") e
  autorizou abrir os demais gates. As duas linhas da ordem executiva passaram
  a `aceito 2026-09-10` e `DOCS-08` passou a `em andamento`.
- `G-CLOUDFLARE` definido pela
  [ADR 0002](docs/decisions/0002-cloudflare-publication.md): produção é o
  branch `main` de `pagelab/epico-site-docs`, Worker `epico-site-docs` em
  Static Assets sem `main`, bindings ou segredos (least privilege
  estrutural), deploy canônico por Workers Builds com
  `npm ci && npm run verify` como comando de build e deploy somente com o
  gate em exit 0, `wrangler deploy` local com verify verde como caminho
  manual e bootstrap, previews fora de `main` apenas em `*.workers.dev` (já
  `noindex` pelo `_headers` nas duas formas de URL), rollback por versions do
  Worker sem rebuild ou por `git revert` reexecutando o pipeline, e
  `docs.epico.site` como Workers Custom Domain da zona `epico.site`, com a
  origem `workers.dev` pública apenas como canary `noindex`.
- Sonda de produção `scripts/probe-production.mjs` escrita para a verificação
  pós-deploy exigida pelo `DOCS-08`, cada critério em verificação própria:
  DNS e TLS (SAN e validade do certificado), HTTP (redirect permanente para
  https, home, `/busca/`, redirect com barra, 404 real com corpo custom),
  CSP estrutural com hashes e `wasm-unsafe-eval` e sem `unsafe-inline`/eval,
  headers de segurança, CORS sem `Access-Control-Allow-Origin` aberto,
  cache/ETag com `immutable` e revalidação 304 real do asset, sitemap 1:1 com
  o dist local com HEAD em cada URL, robots, `llms*.txt` com as quatro
  palavras da política, `search-index.json` byte a byte com o dist e canary
  `workers.dev` com noindex. Ferramenta de sessão como o `probe-csp.mjs`,
  fora do `verify`. `node --check` e markdownlint da ADR verdes.
- Baseline da sessão: `npm run verify` exit 0 duas vezes (antes e depois dos
  arquivos novos), 173 testes, build de 17 páginas, publicação estática PASS,
  zero vulnerabilidades.
- Deploy NÃO executado por bloqueio de credencial: o token do servidor MCP da
  API Cloudflare é inválido (`1000 Invalid API Token` no verify do token e
  `9109` nos endpoints de conta), o OAuth local do wrangler expirou sem
  conseguir renovar e cinco tentativas de `wrangler login` (janela de ~10
  minutos com aba aberta no navegador e notificação do macOS) expiraram sem
  o owner aprovar. Nenhum recurso Cloudflare foi criado ou alterado.
- Setup oficial de agente Cloudflare executado na sequência, a pedido do
  owner (`developers.cloudflare.com/agent-setup/prompt.md`): 14 skills
  oficiais instaladas em `~/.zcode/skills` (wrangler, cloudflare,
  workers-best-practices, durable-objects e demais) e os cinco servidores
  MCP remotos registrados em `~/.zcode/cli/config.json`: api
  (`mcp.cloudflare.com`, já existia com o token `cfat_` expirado), docs
  (`docs.mcp.cloudflare.com`, sem autenticação), bindings, builds e
  observability (os três com o mesmo Bearer do api, a renovar de uma vez).
  Backup do config em `config.json.bak-agent-setup`. Os servidores ficam
  disponíveis depois de reiniciar o agente.
- Próximo passo verificável: owner reiniciar o agente ZCode, renovar o token
  da API em `https://dash.cloudflare.com/profile/api-tokens` e informar o
  novo valor à sessão, que o aplica às quatro entradas autenticadas. Com o
  token válido, a sessão retoma `DOCS-08`: deploy de produção, custom domain
  `docs.epico.site`, Workers Builds e `probe-production.mjs` em verde.

## Checkpoint de 2026-09-10: bootstrap de produção do DOCS-08

- Agente reiniciado com os cinco servidores MCP Cloudflare ativos. O token
  `cfat_` do MCP segue inválido (`1000 Invalid API Token`), mas o OAuth do
  wrangler foi renovado pelo owner (`wrangler whoami` autenticado como
  `contato@uberfacil.com`, account `ff43237266d9602f6f795600729b0bf1`, com
  `workers_scripts`/`workers_routes` write, `zone` read e `ssl_certs` write).
  A ADR 0002 ponto 3 autoriza `wrangler deploy` local com verify verde na
  sessão como bootstrap, então a publicação seguiu por esse caminho. Zona
  `epico.site` confirmada ativa na conta (id
  `c42c09ae7884ffe30ca0f68a0ede83c3`) antes de qualquer mudança.
- `wrangler.jsonc` ganhou a declaração completa da ADR 0002: rota
  `{ "pattern": "docs.epico.site", "custom_domain": true }`, `workers_dev:
  true` e `preview_urls: true`. Achado real do primeiro deploy: com `routes`
  declaradas o wrangler DESLIGA a rota workers.dev salvo declaração
  explícita, e a origem canary respondia 404 com `error code: 1042` (a ADR
  ponto 6 exige a origem publicada como canary). O subdomínio workers.dev
  REAL da conta é `epico` (confirmado via API), não `pagelab` (palpite do
  DOCS-06). Os placeholders `:script`/`:account` do `_headers` sempre casaram
  a origem correta, então só o default da sonda apontava errado. Segundo
  deploy com os três campos: versão `ca95ddeb-1d19-4873-aedf-083b27460b27`
  (o primeiro, só custom domain, foi `6482dc37-7cbb-411e-a517-9169fb3f07c4`),
  73 assets, triggers `https://epico-site-docs.epico.workers.dev` e
  `docs.epico.site` (custom domain).
- Gate `check-publishing.mjs` endurecido na mesma sessão: agora exige
  `workers_dev: true`, `preview_urls: true` e `routes` exatamente igual ao
  custom domain canônico (chave extra ou padrão divergente falha), guardando
  as decisões de deploy da ADR no `verify`. Três testes de mutação novos em
  `tests/publishing.test.ts` (29 no arquivo) e duas provas por mutação no
  `wrangler.jsonc` REAL (sem `workers_dev` e com padrão de rota trocado), cada
  uma derrubando o gate com a violação alvo, restauração conferida por
  checksum. `npm run verify` verde: 176 testes em 9 arquivos, contraste 32
  pares, build de 17 páginas, publicação estática PASS, zero vulnerabilidades.
- `probe-production.mjs` contra a produção real: primeira rodada 11/16. Quatro
  expectativas eram da SONDA, não do produto, e foram corrigidas nela: SAN
  precisa casar wildcard de um rótulo (`*.epico.site` cobre `docs.epico.site`,
  certificado gerenciado Google Trust Services válido até 2026-12-09), o
  redirect de barra final do runtime de static assets é 307 fixo da
  plataforma (aceito 301/302/307/308 com Location canônica), a política
  pública vive só no `llms.txt` por contrato do gate (as variantes full/small
  são conteúdo derivado sem o bloco `details`) e o default da origem canary
  passou ao subdomínio real. Segunda rodada 15/16.
- Verificado em produção (verde): DNS resolvendo, TLS wildcard válido, home
  200 sem `noindex`, CSP com os 10 hashes e `wasm-unsafe-eval` sem
  `unsafe-inline`/`unsafe-eval`, headers de segurança completos, CORS sem
  ACAO aberto, `/busca/` 200 com redirect de barra, 404 real com o corpo
  custom, `immutable` + ETag revalidado com 304 em `/_astro/*`, ETag no HTML,
  sitemap 1:1 com o dist local (16 URLs em HEAD), robots com Sitemap
  canônico, três `llms*.txt` servidos com a política no `llms.txt`,
  `search-index.json` byte a byte igual ao dist e canary workers.dev 200 com
  `noindex` e CSP.
- Única vermelha da sonda: redirect HTTP→HTTPS. `http://docs.epico.site/`
  serve 200 direto (sem redirect permanente). A correção é setting de zona
  (`Always Use HTTPS`, afeta a zona inteira) ou Redirect Rule escopada ao
  host, e o OAuth do wrangler não cobre escrita (nem leitura) de settings ou
  regras de zona (403 código 10000). Fica como ação do owner: dashboard, ou
  token de API renovado com permissão de Zone Rules/Settings para a sessão
  aplicar via API. O HSTS já enviado e o canonical/robots em https mitigam
  conteúdo duplicado enquanto isso.
- `probe-csp.mjs` apontado à produção: funcionalidade íntegra (theme provider
  executando, ToC presente, `/busca/` revelada com índice carregado e input
  habilitado, script inline hostil bloqueado pela CSP). Achado real: a zona
  tem Web Analytics da Cloudflare com injeção automática e o beacon
  `static.cloudflareinsights.com` é bloqueado pela CSP estrita (as três
  violações reportadas são o mesmo beacon). Nenhum tracking ocorre (bloqueado
  por construção). Decisão do owner pendente: desligar a injeção automática
  na zona OU decidir adotar analytics, o que exigiria abrir `script-src`/
  `connect-src` no `_headers`, mudar gate e emendar a ADR.
- Workers Builds bloqueado em duas pontas independentes, ambas confirmadas por
  sondagem: (1) o GitHub App da Cloudflare NÃO está instalado para `pagelab`
  (API do GitHub do owner lista zero instalações) e a doc oficial exige a
  instalação via dashboard (Workers & Pages → Worker → Settings → Builds →
  Connect → GitHub), fluxo web que a API não substitui. (2) A API de Builds
  responde 403 código 10000 até para leitura com o OAuth do wrangler
  (permissão Workers Builds ausente no OAuth). Deixado pronto para a próxima
  sessão: org `pagelab` id `1451087`, repo `epico-site-docs` id `1361499499`,
  build command `npm ci && npm run verify` (ADR ponto 3), trigger de produção
  no `main` e previews fora de `main` já `noindex` pelo `_headers`.
- Commit e push ao fim da sessão cobertos pela autorização durável (verify
  exit 0 na sessão). O deploy em si usou o caminho bootstrap autorizado pela
  ADR e não abriu o gate humano do `G-CLOUDFLARE`, que segue em execução com
  produção no ar.

## Checkpoint de 2026-09-10: domínio canônico tutoriais.epico.site

- Decisão do owner no mesmo dia do deploy: a audiência é majoritariamente
  brasileira e `tutoriais` comunica melhor o propósito do acervo que `docs`.
  Registrada na
  [ADR 0003](docs/decisions/0003-dominio-canonico-tutoriais.md), que
  supersede apenas o ponto 6 da ADR 0002 (anotado no status da própria 0002).
  Slugs publicados permanecem inalterados: só o hostname mudou.
- Troca aplicada em todos os pontos vivos: `site` do `astro.config.mjs`
  (fonte única dos URLs canônicos, sitemap, canonical e política llms, cujo
  texto passou a citar `tutoriais.epico.site`), `Sitemap` do
  `public/robots.txt`, rota do `wrangler.jsonc`, `AGENTS.md`, `README.md` e
  default do `probe-production.mjs` (label de DNS derivado do host). Nenhuma
  ocorrência do domínio antigo resta fora das ADRs e dos checkpoints
  históricos.
- O gate `check-publishing.mjs` parou de fixar hostname por literal: a rota
  exigida passou a ser o hostname do site canônico lido do
  `astro.config.mjs`. Divergência de domínio entre config e deploy derruba o
  gate a partir de agora. Teste de mutação da rota reescrito derivado de
  `SITE`. `npm run verify` verde com 176 testes.
- Deploy da troca (versão `5d188d17-9905-46f2-820b-a1dbc50d477c`): 21 assets
  reenviados (arquivos com URLs novos: sitemap, robots, llms, HTMLs com
  canonical) e 52 reaproveitados. A API confirma `tutoriais.epico.site`
  anexado ao Worker `epico-site-docs` e `docs.epico.site` removido da conta,
  sem custom domain órfão (`epico.site` e `beta.epico.site` seguem anexados a
  outros Workers do owner, intocados).
- Verificação pós-troca: `probe-production.mjs` 15/16 no novo domínio (DNS,
  TLS wildcard válido até 2026-10-19, CSP com os 10 hashes, headers de
  segurança, `/busca/`, 404 custom, cache/ETag com 304, sitemap 1:1 servindo
  `tutoriais.epico.site`, robots, llms, `search-index.json` byte a byte e
  canary workers.dev com noindex). O hostname antigo não resolve mais
  (registro DNS removido junto com o custom domain). A única vermelha segue
  sendo o redirect HTTP→HTTPS, agora aplicável ao novo hostname, a mesma
  pendência de zona do owner. `probe-csp.mjs` no novo domínio: funcionalidade
  íntegra, script hostil bloqueado e as mesmas três violações do beacon de
  Web Analytics da zona (decisão do owner pendente).
- Sem redirect do hostname antigo por decisão registrada na ADR 0003:
  a publicação no domínio antigo durou horas sem divulgação e Redirect Rule
  exige permissão de zona que a sessão não tem. O caminho fica documentado
  caso links tenham sido salvos.
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-10: fechamento do DOCS-08

- Token `cfut_` aplicado pelo owner nas quatro entradas autenticadas do
  `~/.zcode/cli/config.json` (`cloudflare-api`, `cloudflare-bindings`,
  `cloudflare-builds`, `cloudflare-observability`, mesmo valor conferido).
  Verify da API: `active`. Zonas e conta listadas com o token: zona
  `epico.site` (id `c42c09ae7884ffe30ca0f68a0ede83c3`) e conta
  `ff43237266d9602f6f795600729b0bf1`, iguais aos ids registrados.
- Triggers do Workers Builds conferidos por API: o owner já tinha conectado
  o repo (repo_connection `73d43a6d`, repo `epico-site-docs` id `1361499499`,
  provider `github`, org `pagelab` id `1451087`) e deixado os DOIS triggers
  exatamente como a ADR 0002 define: produção (`ea467d5c`) com
  `branch_includes ["main"]`, build command `npm ci && npm run verify` e
  deploy `npx wrangler deploy`; preview (`7f74ef20`) com todas as branches
  exceto `main`, o mesmo gate e deploy `npx wrangler versions upload`
  (versão de preview, sem promover). Worker tag
  `f433b2be6327495a938ab47307bac494`, build token próprio da conta.
- Build manual de validação disparado pela API (`907df2a1`, branch `main`):
  o ambiente detectou `nodejs@24.20.0` e `npm@11.19.0` do `.nvmrc` e do
  `package.json`, o clone e o `npm clean-install` passaram, e o build
  FALHOU dentro do gate: `markdownlint` MD034 em `STATE.md:289`, a URL do
  GitHub App escrita crua no bookmark do commit `c3e8ab9` (escrito depois
  do verify daquela sessão, então nunca tinha sido lintado). O deploy foi
  bloqueado com o gate vermelho, que é a prova estrutural do critério da
  ADR 0002: nenhum deploy sem verify exit 0. O histórico de builds contou a
  mesma história: o build do push do bookmark `c3e8ab9` (`66054cfa`) tinha
  falhado pelo mesmo MD034, e o build da conexão original (`4b05ed63`,
  commit `c3352c3`) tinha passado com deploy.
- Correção: a URL ganhou delimitadores `<...>` no `STATE.md` (commit
  `366ad28`), `npm run verify` local exit 0 e push. O trigger automático de
  push disparou o build `72f8af46` (commit `366ad28`) sem intervenção:
  SUCCESS, deployment `99adcca2` às 17:55:16Z e versão
  `0cee9266-f07e-464a-8791-9999ea6122f5` em produção. O ciclo canônico
  push no `main` → build → gate → deploy está validado ponta a ponta, nos
  dois sentidos (gate vermelho bloqueia, gate verde publica).
- Single Redirect HTTP→HTTPS criado por API com a permissão
  `Redirecionamento único: Editar` do token: PUT no entrypoint da fase
  `http_request_dynamic_redirect` da zona `epico.site` (ruleset
  `afc7e7ad004241f2864b82cddc64ddfe`, antes vazio), regra `ref`
  `tutoriais_http_to_https` com expressão
  `(not ssl) and (http.host eq "tutoriais.epico.site")`, ação `redirect`
  301 para `concat("https://tutoriais.epico.site", http.request.uri.path)`
  com `preserve_query_string`. Escopo restrito ao host novo: o hostname
  antigo segue sem redirect por decisão da ADR 0003. Validação empírica:
  `http://` raiz responde 301 com Location `https://tutoriais.epico.site/`,
  `http://tutoriais.epico.site/busca/?q=dominio` preserva path e query no
  Location, e `https://` direto responde 200 sem loop. Nenhum outro host da
  zona foi tocado.
- `scripts/probe-production.mjs` 16/16 contra produção (antes 15/16): DNS,
  TLS wildcard válido, redirect HTTP→HTTPS agora VERDE com 301 e Location
  https, home 200 sem noindex, CSP com os 10 hashes e `wasm-unsafe-eval`,
  headers de segurança, CORS sem ACAO aberto, `/busca/` 200 com redirect de
  barra, 404 real com corpo custom, `immutable` com ETag revalidado em 304,
  sitemap 1:1 com o dist local (16 URLs), robots com Sitemap canônico, os
  três `llms*.txt` com a política no `llms.txt`, `search-index.json` byte a
  byte igual ao dist e canary workers.dev 200 com noindex e CSP. A sonda
  validou o deployment novo do Workers Builds.
- `DOCS-08` concluído e `G-CLOUDFLARE` fechado. Pendências separadas do
  owner, fora do task: beacon de Web Analytics da zona (segue bloqueado
  pela CSP estrita, sem tracking; desligar a injeção na zona ou adotar
  analytics deliberadamente com emenda da ADR 0002), visibilidade pública
  do remoto e a abertura de `PANEL-01A`, agora desbloqueado tecnicamente
  pelo Docs em produção, em sessão própria no workspace Área de Clientes.
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-10: ADR 0004/0005 — analytics adotado e repo público

- O owner decidiu as duas pendências separadas do fechamento do `DOCS-08`:
  adotar o Web Analytics da Cloudflare com decisão registrada e aprovar a
  visibilidade pública do repositório remoto.
- [ADR 0004](docs/decisions/0004-web-analytics-cloudflare.md) registrou a
  adoção pela injeção automática da zona, sem snippet manual: o HTML do
  `dist` continua sem scripts de terceiros e o canary `workers.dev`, fora
  da zona, não recebe injeção. A evidência veio do HTML servido: a edge
  injeta `<script type="module">` com path versionado
  (`beacon.min.js/v31edd6df...`) e SRI, então a autorização mínima estável
  em `script-src` é o host `https://static.cloudflareinsights.com` (o
  caminho exato da FAQ oficial quebraria a cada atualização do beacon).
  `connect-src` permanece exatamente `'self'` porque a injeção automática
  reporta para o próprio domínio, forma documentada pela FAQ. O produto é
  cookieless e sem PII, e a política do `llms.txt` não mudou.
- Endurecimento simétrico ao `wasm-unsafe-eval` do DOCS-07: o gate
  `check-publishing.mjs` passou a EXIGIR o host do beacon em `script-src`
  com mensagem própria citando a ADR, a fixture válida dos testes ganhou o
  host e um teste de mutação novo confirma que a remoção derruba o gate
  (177 testes no total). Prova por mutação no `public/_headers` REAL:
  remoção do host derruba `check-publishing.mjs` com a violação alvo e a
  restauração foi conferida por checksum. `npm run verify` exit 0.
- Deploy pelo ciclo canônico: push `5936c02` → build `7a426b3b` SUCCESS →
  produção servindo a CSP com o host do beacon. `probe-production.mjs`
  16/16 e `probe-csp.mjs` contra produção com ZERO violações de console
  (antes três, todas do beacon bloqueado), `/busca/` funcional, ToC
  presente e script inline hostil continuando bloqueado. A coleta do
  analytics está ativa no custom domain.
- [ADR 0005](docs/decisions/0005-repositorio-publico.md) registrou a
  visibilidade pública do `pagelab/epico-site-docs` (supersede pontual do
  "privado" no ponto 1 da ADR 0002, anotado no status dela). Antes da
  troca, o histórico INTEIRO do git foi escaneado por credenciais reais
  (padrões de valor `cfut_`/`cfat_`/`ghp_`/`github_pat_`/`npm_`/AKIA,
  chaves privadas e Bearer longos): zero matches. Os únicos achados do
  scan amplo foram os hashes SHA-256 públicos da própria CSP, fixtures de
  teste com hashes falsos e a sonda do lint que usa uma string
  `BEGIN RSA PRIVATE KEY` fake para provar a barreira. O repositório foi
  tornado público via `gh repo edit` e confirmado `visibility: PUBLIC` em
  <https://github.com/pagelab/epico-site-docs>.
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-14: verificação pós-adoção do analytics

- Verificação de fechamento da ADR 0004 além do beacon carregando: a coleta
  produz dado? A evidência HTTP veio de sonda descartável Chrome headless +
  CDP (mesma família do `probe-csp.mjs`, fora do `verify`): o GET do módulo
  `beacon.min.js/v31...` responde 200 pela CSP nova, o POST para
  `https://tutoriais.epico.site/cdn-cgi/rum?` leva o payload RUM completo
  (location real, timings, versões) e responde 204, com zero erros de
  console. O beacon carrega E envia.
- A leitura agregada veio da GraphQL Analytics API
  (`rumPageloadEventsAdaptiveGroups`, escopo da conta, token `cfut_` com
  `Zona: Ler`): o `siteTag` do `data-cf-beacon` servido no HTML
  (`370569bf...`, identificador público do site da zona) soma ZERO pageviews
  entre 2026-09-10 e 2026-09-14, enquanto os demais sites da conta
  contabilizam quase em tempo real (12 e 49 eventos só em 14/09). Duas
  visitas reais geradas pela sonda antes da re-consulta seguem ausentes do
  dataset.
- Achado honesto: a edge ACEITA o RUM (204) mas o dataset do site da zona
  não contabiliza. A listagem de sites RUM por REST
  (`/accounts/{id}/rum/site_info`) recusa Bearer (erro 10405), então a
  sessão não distingue site pausado ou legado de defasagem do produto. A
  conferência final é do owner no dashboard da zona (Analytics & Traffic):
  se zerar lá também, o caminho é desligar e religar o Web Analytics da
  zona, que gera site novo. A CSP da ADR 0004 autoriza por HOST e não por
  token, então nenhuma dessas hipóteses quebra o acervo.
- `README.md` ganhou a política pública de uso (link para o `llms.txt`
  servido) e a seção de publicação e contribuição (Workers Builds no `main`
  com gate obrigatório, PR para externos), para a audiência externa que a
  ADR 0005 trouxe.
- Verify exit 0 na sessão. Commit e push cobertos pela autorização durável.

## Checkpoint de 2026-09-14: nomes públicos Núcleo, Horizonte e Fronteira

- Ordem direta do owner para sincronizar o acervo com os nomes publicados na
  Área de Clientes `0.129.0`. Mapeamento confirmado no `STATE.md` daquele
  workspace: `static_conversion` → **Núcleo**, `headless_setup` →
  **Horizonte** e `headless_agency` → **Fronteira**. As chaves operacionais
  não mudaram.
- Seis artigos canônicos em `src/content/docs/` foram revisados: lista dos
  três serviços, escolha e limites de cada modalidade, personalização,
  revisão, publicação, suporte, propriedade, preços e FAQ. Os seis
  `lastReviewed` passaram a `2026-09-14`. Nenhum slug ou URL mudou.
- O vocabulário durável do repositório foi sincronizado em `AGENTS.md`.
  `scripts/lint-content.mjs` agora rejeita os três nomes históricos no acervo
  público, com quatro provas permanentes em `tests/lint-policy.test.ts` (uma
  por nome retirado e uma positiva para os três nomes públicos).
- Escopo deliberado: os cards do catálogo **Serviços** na Área de Clientes
  não foram alterados. O `STATE.md` daquele workspace registra que preço,
  escopo e CTA desses cards ainda dependem da decisão da landing e não têm
  mapeamento 1:1. Os arquivos antigos de proveniência em
  `Area-de-clientes/docs/knowledge-base/` também não são a autoridade
  editorial e não foram convertidos em uma segunda cópia do acervo.
- Gate local no runtime fixado Node `24.20.0` + npm `11.19.0`: `npm run
  verify` exit 0, Astro Check sem diagnósticos, lint e política de conteúdo
  PASS, 181 testes, 32 pares de contraste PASS, build estático de 17 páginas,
  publicação PASS, zero vulnerabilidades e política de install scripts PASS.
  Mudança seguiu pelo fluxo editorial em branch e PR, sem deploy direto.
- PR #1 integrado pelo owner em 2026-09-14 no merge commit `cc6913b`. Workers
  Build de produção `08831b18` concluiu com sucesso. A sonda canônica passou
  16/16 e os seis artigos foram lidos pela origem pública: todos contêm
  Núcleo, Horizonte e Fronteira e nenhum contém os três nomes históricos.

## Checkpoint de 2026-09-14: prefixo Site e ordem canônica dos serviços

- Nova decisão direta do owner, que refina os rótulos públicos sem alterar o
  mapeamento operacional: usar sempre **Site Núcleo**, **Site Horizonte** e
  **Site Fronteira**. Quando os três estiverem em uma lista, a ordem é
  obrigatoriamente Núcleo → Horizonte → Fronteira.
- Os mesmos seis artigos canônicos foram sincronizados. As listas de formatos,
  disponibilidade da publicação, itens da etapa, escopo de suporte e tabela de
  preços foram reordenadas quando reuniam os três serviços. Referências em
  títulos, parágrafos e links descritivos receberam o prefixo `Site`. Datas de
  revisão permanecem em `2026-09-14` e nenhum slug ou URL mudou.
- `AGENTS.md` registra a grafia e a ordem. A barreira de conteúdo continua
  rejeitando os três nomes históricos e agora também recusa `Núcleo`,
  `Horizonte` ou `Fronteira` sem o prefixo `Site`. Blocos de lista ou tabela
  que contenham os três nomes falham fora da ordem canônica.
- A suíte permanente de vocabulário cresceu de quatro para dez provas: três
  nomes históricos proibidos, três nomes públicos incompletos proibidos, frase
  com os nomes completos aceita, lista e tabela em ordem errada rejeitadas e
  lista na ordem correta aceita. Total do projeto: 187 testes.
- Escopo preservado: chaves internas, catálogo comercial da Área de Clientes,
  fontes históricas de proveniência, preço, escopo e CTA não foram alterados.
  Mudança segue pelo fluxo editorial na branch
  `codex/site-prefixo-servicos`, com merge e produção sujeitos ao PR.

## Checkpoint de 2026-09-15: fechamento do PR #2 e tutoriais do painel do kit

- O owner declarou as features e o QA verdes, sem pendências, e a sessão
  fechou o fluxo previsto: PR #2 (`codex/site-prefixo-servicos`) integrado no
  merge commit `83c66ed`, Workers Build de produção concluído com sucesso,
  `scripts/probe-production.mjs` 16/16 e conferência por HTTP dos artigos
  servidos: todos os seis com os nomes completos e zero formas históricas ou
  incompletas (o artigo de domínio não cita serviços, como antes). O item
  `codex/site-prefixo-servicos` do `▶ Próxima ação` anterior está cumprido.
- `DOCS-09` aberto por ordem direta do owner: as categorias de tutoriais
  passam a incluir a operação das seções do painel do kit `epico-base` no
  WordPress. Nada existia sobre isso no acervo.
- Análise do painel feita por leitura do código do kit (somente leitura,
  nenhuma escrita em `Produto/Kits`): página unificada `epico-site` com nove
  abas laterais (Branding, Publishing, Features, Lead Generation,
  Integrations, Privacy, Custom Code, Management, Support), submenu Licença,
  telas Todos os leads e Todas as iscas e atalho na admin bar. Inventário de
  cada opção com rótulo pt_BR do catálogo `epico-base-pt_BR.po`, valor padrão,
  efeito real (rota REST consumida pelo build, runtime ou inerte) e
  motivação histórica (docblocks e histórico git do kit), consolidado por
  cinco agentes de leitura contra o commit de referência
  `8b7c7cdae1ed62d7332e10d1a9195af9e7a295b2` (plugin 1.24.1).
- Nova área `painel-epico-site` ("Painel Épico Site") inserida em
  `src/lib/topics.mjs` entre Editar seu site e Serviços e suporte: sidebar,
  allowlist de `topic`, `/busca/` e índice passam a incluí-la pela fonte
  única. O 404 deixou de citar "seis áreas" e passou a texto neutro em
  contagem.
- Doze artigos novos, um por seção do painel: visão geral do painel (index),
  identidade visual, publicação do site, recursos do site, captura de leads,
  iscas e notificações, gerência dos leads, integrações, privacidade e
  consentimento, código extra, gerenciamento e suporte com licença. Geração
  de leads foi dividida em três artigos por tamanho (captura, entrega e
  telas de leads), e Suporte e Licença compartilham um artigo por afinidade.
  Cada artigo cobre todas as opções da seção, com o que faz, o padrão e
  quando o efeito aparece (publicação automática, efeito imediato ou painel
  apenas). Slugs ASCII permanentes pensados para o link futuro do painel.
- Decisões editoriais deliberadas: os campos restritos ao operador (endereço
  de publicação da Cloudflare, acesso à Cloudflare) são descritos como
  configuração da equipe Épico, sem passo a passo de credencial, seguindo o
  desenho do próprio painel que os esconde do cliente. O tutorial de Turnstile
  registra a ordem recomendada pelo painel (chaves, salvar, conferir, ativar).
  Nenhum e-mail, caminho local ou endereço local entra no conteúdo, e a
  cerca de código CSS do artigo de código extra é a única do acervo com ponto
  e vírgula, dentro da cerca (exempta pelo lint por construção).
- Proveniência ampliada com as doze linhas de conteúdo novo e o parágrafo da
  origem factual (código do kit no commit de referência), guardada por
  `tests/provenance.test.ts` verde.
- Gate no runtime fixado Node `24.20.0` + npm `11.19.0`: `npm run verify`
  exit 0, Astro Check sem diagnósticos, lint e política de conteúdo PASS,
  187 testes, 32 pares de contraste PASS, build de 29 páginas (12 novas),
  índice de busca com 27 entradas em 7,4 kB (tetos de 200 e 256 KiB
  preservados), publicação PASS, zero vulnerabilidades e install scripts
  PASS. O markdownlint exigiu converter os rótulos de grupo do pop-up e do
  chat em títulos de nível 3 (MD036), corrigido na sessão.
- Mudança segue pelo fluxo editorial na branch
  `codex/tutoriais-painel-epico-site`, com merge e produção sujeitos ao PR.
  Os links do painel do kit para estas páginas são trabalho futuro do lado
  do kit, fora deste repositório.

## Checkpoint de 2026-09-15: integração do PR #3 e fechamento do DOCS-09

- O owner revisou o PR editorial e declarou a revisão ok, autorizando a
  integração dos novos docs do painel. PR #3
  (`codex/tutoriais-painel-epico-site`) integrado no merge commit `52cce8e`
  pelo fluxo de merge commit, a mesma forma dos PRs #1 e #2.
- Workers Build de produção do commit de merge concluído com sucesso (check
  run "Workers Builds: epico-site-docs" com conclusion `success`), deploy
  liberado pelo gate `npm ci && npm run verify` verde conforme a ADR 0002.
  Versão em produção `02128101-28c9-4877-bd27-108fbf557a71`, deployment de
  2026-09-15T14:32:50Z.
- `scripts/probe-production.mjs` 16/16 contra produção: DNS, TLS, redirect
  HTTP→HTTPS, home 200 sem noindex, CSP com os 10 hashes, headers de
  segurança, CORS sem ACAO aberto, `/busca/`, 404 custom, `immutable` com
  ETag revalidado em 304, sitemap 1:1 com o dist local em 28 URLs, robots,
  os três `llms*.txt` com a política, `search-index.json` byte a byte com o
  dist (27 entradas) e canary workers.dev com noindex e CSP.
- Conferência HTTP da nova área em produção: as 12 rotas de
  `/painel-epico-site/` respondem 200, o índice de busca serve as 12
  entradas novas com `topic` `painel-epico-site` (27 no total), a sidebar de
  página interna linka `/painel-epico-site/` e a navegação manual da
  `/busca/` traz o card "Painel Épico Site" no HTML estático (degradação
  sem JavaScript preservada com a sétima área).
- `DOCS-09` concluído. `G-PANEL` liberado: a condição "Docs publicado e
  conferido" está satisfeita e a integração no plugin (`PANEL-01A`) abre por
  ordem do owner em sessão própria no workspace Área de Clientes, usando os
  slugs publicados como mapa de URLs. A conferência do dashboard do Web
  Analytics da zona `epico.site` segue follow-up independente do owner.
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-15: cópia do deep link de títulos (DOCS-10)

- Ordem direta do owner: o ícone de corrente no hover dos títulos precisava
  copiar o link daquele ponto do artigo, não apenas navegar. Implementado
  como script público estático `public/scripts/anchor-link-copy.js`,
  carregado em todas as páginas pelo hook público `head` do Starlight
  (module, mesmo pipeline das fontes). A CSP não mudou: script externo
  same-origin é autorizado por `'self'`, o conjunto exato de hashes dos
  scripts inline permanece o mesmo e o gate `check-publishing.mjs` seguiu
  PASS sem edição.
- Comportamento: clique primário simples previne a navegação, copia a URL
  absoluta da seção com o fragmento percentual-codado (Clipboard API com
  fallback `execCommand`) e confirma por 2 s trocando a corrente por um
  check (mesma geometria do ícone do vendor via fill/mask no próprio SVG)
  mais rótulo flutuante "Link copiado" e anúncio em região live. Clique com
  cmd/ctrl/shift/alt, botão do meio e teclado com modificador seguem
  nativos; sem JavaScript o link navega para o fragmento como antes.
- O rótulo acessível da âncora passou a declarar a ação: override
  `heading.anchorLabel` em `src/content/i18n/`. Achado estrutural na sessão:
  o lookup do vendor casa o nome do arquivo com o `lang` BCP-47 do locale
  (`pt-BR`), então o histórico `pt-br.json` (minúsculo) nunca aplicava; o
  arquivo foi renomeado para `pt-BR.json` (git mv). Em filesystem
  case-insensitive o store da content layer exigiu limpar `.astro` para o
  rename valer no build local.
- Barreira preservada: o tema segue sem URL remota no CSS. O namespace do
  SVG do check ficou percentual-codado dentro do data URI da máscara
  (`http%3A%2F%2F...`), porque `tests/theme.test.ts` proíbe `http`/`//` em
  `theme.css`; data URI é recurso inline, não remoto.
- Feedback visual com o par de botão primário já medido pelo gate de
  contraste (`--sl-color-text-invert` sobre `--sl-color-bg-accent`, AA nas
  duas paletas), sem tocar no gate.
- Suíte nova `tests/anchor-copy.test.ts` (11 testes, 198 no total):
  funções puras importadas dos MESMOS bytes servidos em produção
  (codificação do fragmento, rejeição de href externo/relativo), contrato
  do head, barreiras (sem innerHTML/eval/fetch/URL externa no script),
  tokens do tooltip, dicionário e presença do script em TODAS as páginas do
  dist quando o dist existe. Três provas por mutação (script fora do head,
  `isCopyActivation` aceitando Ctrl, tooltip fora do par medido), cada uma
  derrubando exatamente um teste, com restauração byte a byte.
- Sonda empírica `scripts/probe-anchor-copy.mjs` (ferramenta de sessão,
  Chrome headless via CDP contra `wrangler dev` com os headers reais):
  clique real do mouse copiou
  `.../publicacao-do-site/#endere%C3%A7o-p%C3%BAblico-do-site` byte a byte,
  a URL da página não ganhou hash, `data-copied` + região live + tooltip
  presentes, estado restaurado após 2 s, Ctrl+clique não interceptado e
  ZERO violações de CSP ou erros de console. Screenshot inspecionado
  confirmando check alinhado à linha do título e tooltip sobre o ícone nas
  duas conferências visuais.
- Gate completo no runtime fixado: `npm run verify` exit 0 (Astro Check sem
  erros, lint e política PASS, 198 testes, 32 pares de contraste PASS, build
  de 29 páginas, publicação PASS, zero vulnerabilidades, install scripts
  PASS). Ressalva única e esperada: warning de deprecação do
  `document.execCommand` no fallback, aceito porque o caminho primário é a
  Clipboard API.
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).
- Produção confirmada na mesma sessão: push `983d57a` com Workers Build verde,
  `scripts/probe-production.mjs` 16/16 e conferência HTTP do script servido em
  `/scripts/anchor-link-copy.js`, da tag no HTML da página e do rótulo
  "Copiar link da seção" renderizado no acervo público.
- Ajustes diretos do owner na sequência do fechamento: ícone de corrente em
  `1.5rem`, primeiro parágrafo do conteúdo em itálico (substituindo o centro,
  com o teste do tema sincronizado e negativa do `text-align`) e
  `.link-title` da paginação com `--sl-text-xl`, `text-wrap: balance` e
  `display: inline-block`. Estilos computados conferidos no dist (24px no
  ícone, italic/start no parágrafo, 20px/balance/inline-block no link-title)
  com screenshots inspecionados; `npm run verify` exit 0 nas três ordens.

## Checkpoint de 2026-09-16: DOCS-11 — âncoras por seção do painel

- Pedido do owner na sessão do kit `epico-base`: o painel volta a exibir, ao
  lado de cada título de seção, o botão que abre o tutorial daquela seção.
  O botão precisa de uma âncora por seção, e seis seções do painel não tinham
  uma. Onde faltava explicação, ela foi escrita, não apenas titulada.
- `painel-epico-site/integracoes.md`: a seção "Rastreamento e análise" tinha
  Google Tag Manager, Google Analytics e Meta Pixel como três itens de lista.
  Cada um virou subseção com passo a passo, onde encontrar o ID e o que a
  opção faz. O Analytics ganhou a opção "Adicionar o trecho de código da
  integração", que existe no painel e não estava documentada.
- `painel-epico-site/recursos-do-site.md`: a seção "Módulos e blocos do
  editor" tinha os três grupos como itens de lista. Cada um virou subseção,
  com a distinção entre módulo (traz um tipo de conteúdo inteiro), bloco de
  seção (seção pronta e fechada) e bloco de post (componente do corpo).
- `painel-epico-site/captura-de-leads.md` e
  `painel-epico-site/iscas-e-notificacoes.md`: as referências ao Turnstile e
  ao Preferred Sources entraram no corpo das seções. O painel apontava direto
  para esses dois endereços de terceiros e passa a apontar para o acervo,
  então a fonte oficial precisava continuar alcançável em um clique.
- Seis âncoras novas conferidas no `dist` após o build: `google-tag-manager`,
  `google-analytics`, `meta-pixel`, `módulos-de-monetização`,
  `blocos-de-seção` e `blocos-de-post`. Nenhum slug de artigo mudou, e as
  âncoras que já existiam continuam nos mesmos títulos.
- `lastReviewed` de 2026-09-16 nos quatro artigos tocados.
- Gate: `npm run verify` exit 0 no runtime fixado (build de 29 páginas,
  publicação PASS, zero vulnerabilidades, install scripts PASS).
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-28: DOCS-12 — entrega protegida das iscas digitais

- `painel-epico-site/iscas-e-notificacoes.md`: a seção "Entrega da isca
  digital" ganhou a subseção "Como o arquivo da isca fica protegido" (link
  temporário de uma hora, arquivo fora do site, pasta privada com endereço
  secreto, bloqueio em Apache e LiteSpeed, regra de hospedagem em nginx,
  revogação ao trocar a isca). A seção "Ocultar iscas dos mecanismos de busca"
  saiu, junto com o interruptor que ela descrevia.
- `painel-epico-site/gerencie-os-leads.md`: o tipo "Arquivo para download"
  aponta para a subseção nova.
- Âncora nova conferida no `dist`: `como-o-arquivo-da-isca-fica-protegido`,
  e o link cruzado resolve. A âncora `ocultar-iscas-dos-mecanismos-de-busca`
  deixou de existir. Quem chegar por ela (painel anterior à 1.41.0) cai no topo
  do mesmo artigo.
- `lastReviewed` de 2026-09-28 nos dois artigos. Proveniência anotada.
- Gate: `npm run verify` exit 0 no runtime fixado (Node 24.20.0, npm 11.19.0,
  198 testes, política de conteúdo, contraste, publicação e install scripts
  PASS).
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-09-28: DOCS-13 — aba Recursos reorganizada

- `painel-epico-site/recursos-do-site.md` foi reorganizado pelas quatro
  sub-abas do painel: **Geral**, **Interação**, **Experiência** e **Módulos e
  blocos do editor**. Cada grupo virou subseção, e as âncoras que já existiam
  (`modo-escuro`, `compartilhamento`, `leitura-em-voz-alta`,
  `visualização-de-posts`, `comentários`, `conversa-nas-redes`,
  `página-de-linha-do-tempo`, `módulos-de-monetização`, `blocos-de-seção` e
  `blocos-de-post`) continuam nos mesmos títulos, porque o slug vem do texto do
  título e não do nível dele.
- Âncoras novas conferidas no `dist`: `estrutura-do-post`,
  `recursos-adicionais`, `imprimir`, `barra-de-ferramentas-do-post`,
  `experiência-de-leitura`, `listagens-de-posts` e `rolar-para-o-topo`. As duas
  últimas já eram usadas pelo painel e a sonda `tutorials:probe` do kit as
  reprovava como ausentes.
- Texto conferido contra o painel real do wp-dev (rótulos, valores padrão,
  faixas e regras de aparecimento), lido em português pelo próprio WordPress.
  A opção Fixar barra de compartilhamento saiu de "Compartilhamento" e o texto
  aponta para a Barra de ferramentas do post.
- `lastReviewed` de 2026-09-28. Proveniência anotada em `docs/provenance.md`.
- Gate: `npm run verify` exit 0 no runtime fixado (Node 24.20.0, 198 testes,
  política de conteúdo, contraste, publicação e install scripts PASS).
- Commit e push cobertos pela autorização durável (verify exit 0 na sessão).

## Checkpoint de 2026-10-02: DOCS-14 (QA dos tutoriais do painel)

Pedido direto do owner na sessão do kit epico-base. Revisão das nove abas,
222 definições de campos (uma legada fora do seletor), controles compostos,
51 headings e guias complementares. Matriz e achados em
`docs/qa-painel-tutoriais-2026-10-02.md`. Doze artigos revisados, seção nova de
captura fixada e passos novos de compartilhar seleção, Zen manual e RD API.
Slugs e âncoras anteriores preservados.

A primeira execução de `npm run verify` passou check, lint, 198 testes,
contraste, build e publicação, mas foi bloqueada no npm audit por dependências
transitivas com gravidade high. Correção de dependências restrita à abertura
desse gate, sem alterar comportamento editorial ou visual do acervo.

Gate final `npm run verify` exit 0: 198 testes e 29 páginas, high/critical
zerados, cinquenta destinos do painel no HTML e todos os títulos anteriores
preservados. Wrangler 4.147.0, devalue 5.9.4, undici 7.29.1 e whitelist de
workerd atualizados só para abrir o gate. Quatro avisos moderate anteriores
permanecem fora do recorte. Fonte `993ab83` pushada e publicada pelo Workers
Builds. Sonda de produção 16/16 PASS, cinquenta âncoras do painel em dez
artigos PASS. Título e seção novos da captura confirmados no acervo público.

## Checkpoint de 2026-10-09: gate de audit reaberto com exceção nomeada do `braces`

Medição no runtime fixado (Node 24.20.0, npm 11.19.0): `npm run verify` passava
check, lint, testes, contraste, build e publicação, e falhava só em
`npm run audit` com 11 advisories high, publicados depois do verify verde de
2026-10-02. Mesmo recorte do `DOCS-14`: abrir o gate, sem mudança editorial ou
visual, com o menor conjunto de dependências.

Corrigido (11 high caem para 6):

- `wrangler` 4.147.0 para 4.149.0, que traz `miniflare` 5.20261006.1-alpha,
  `workerd` 1.20261006.1 e `sharp` 0.35.5.
- Override `sharp` de `^0.35.4` para `^0.35.5` (GHSA-wq5f-xc86-pv6w, librsvg).
  Cobre também a cópia usada pelo Astro.
- `markdownlint-cli2` 0.23.2 para 0.23.3 (globby 16.2.4, markdown-it 15).
- `http-cache-semantics` 4.2.0 para 4.3.0 e `source-map-js` 1.2.1 para 1.2.2,
  por `npm update` direcionado. `npm audit fix` cheio não foi usado para não
  alterar os moderate, que seguem fora do recorte.
- `allowScripts`: `workerd@1.20261001.1` trocado por `workerd@1.20261006.1` via
  `npm install-scripts approve`. A entrada `esbuild@0.28.1` ficou sem pacote
  instalado (o esbuild do wrangler foi deduplicado para 0.28.2) e permanece
  inofensiva na lista. `check-install-scripts.mjs` PASS.

Remanescente: os seis high que sobram têm uma única raiz, GHSA-vfj7-8cjw-p6xm
(`braces` até 3.0.3, CVSS 7.5, estouro de pilha com padrões aninhados). O
advisory foi atualizado em 2026-10-02T22:36Z, depois do verify do `DOCS-14`.
Não existe versão corrigida: 3.0.3 é a última publicada e o advisory não
informa versão patched, então nenhum override exato resolve. A cadeia é
`braces` de `micromatch` 4.0.8 (também a última), que vem de `fast-glob` e
`globby` (`markdownlint-cli2`, dependência direta, inclusive no 0.23.3) e de
`starlight-llms-txt` (dependência de produção, inclusive no 0.12.0).

Descartado:

- O único fix que o npm oferece é o downgrade major para `starlight-llms-txt`
  0.1.2 (e `markdownlint-cli2` 0.21.0), destrutivo. Não aplicado.
- `npm audit --omit=dev` continua vermelho, porque `starlight-llms-txt` está em
  `dependencies`.
- Alias de `braces` para fork não verificado: troca a cadeia de suprimentos por
  um risco maior que o do advisory.

Exposição prática: os padrões de glob vêm de configuração do mantenedor
(`exclude: ['404']` do llms-txt e os globs do script `lint`), sem entrada remota
em runtime. O efeito possível é derrubar o processo de build ou lint, não o site
publicado.

Decisão do owner em 2026-10-09: opção A. As alternativas ficaram descartadas:
aguardar o `braces` (B) manteria todo push no `main` sem chegar à produção, e
remover `markdownlint-cli2` e `starlight-llms-txt` (C) trocaria o lint de
Markdown e a geração dos `llms*.txt`, tarefa de porte G para um advisory sem
exposição prática.

Implementação da opção A:

- `scripts/check-audit.mjs` substitui `npm audit --audit-level=high` no script
  `audit` (o `verify` não mudou, ainda chama `npm run audit` antes de
  `check-install-scripts.mjs`). Lê `npm audit --json` e exige que todo
  advisory high ou critical esteja em `allowedAdvisories`, por id GHSA E nome
  do pacote. Hoje a lista tem uma entrada: GHSA-vfj7-8cjw-p6xm (`braces`),
  decidida pelo owner em 2026-10-09. Um advisory novo, inclusive no próprio
  `braces`, falha.
- Expira sozinha: se o npm passar a indicar correção sem quebra de major para o
  `braces` (`fixAvailable` verdadeiro ou `isSemVerMajor: false`), o gate falha
  mandando rodar `npm audit fix` e remover a entrada. O downgrade major que o
  npm hoje sugere não conta.
- Falha fechada: relatório que não é JSON, erro do npm, timeout, formato fora de
  `auditReportVersion` 2, metadata com high ou critical que o relatório não
  detalha e nó high sem advisory raiz alcançável bloqueiam.
- A exceção vigente é impressa em todo `verify`, para aparecer nos logs do
  Workers Builds.
- `tests/audit-gate.test.ts`: 25 testes sobre relatórios sintéticos, sem rede.
  Dez provas por mutação (exceção sem checagem, nome do pacote ignorado, sem
  expiração, critical fora do bloqueio, major contando como correção, nó órfão,
  metadata, erro do npm, versão do relatório e ciclo em `via`) derrubaram
  testes, com restauração por checksum. A mutação do critical sobreviveu na
  primeira rodada porque o teste passava pela mensagem do cruzamento com a
  metadata, e a asserção foi apertada para exigir pacote e GHSA.
- Sonda sobre o relatório real do npm: com a lista de exceções vazia, o gate
  reprova só o `braces` (cadeia de seis nós); com a lista vigente, PASS.

Como remover a exceção: quando `npm view braces versions` listar versão acima
de 3.0.3 ou o gate falhar com "expirou", rodar `npm audit fix`, apagar a
entrada de `allowedAdvisories` e ajustar o teste que fixa a lista em uma
entrada.

Gate: `npm run verify` exit 0 no runtime fixado (Node 24.20.0, npm 11.19.0):
check sem diagnósticos, lint, 223 testes (os 198 anteriores mais 25 novos),
contraste, build de 29 páginas, publicação estática, audit com a exceção
nomeada e install scripts PASS. A contagem de 206 testes citada no pedido não
bate com esta árvore (198 antes), provavelmente por incluir o `DOCS-15` do
worktree irmão.

Integração (por ordem do owner, que autorizou PR, merge e deploy): PR #4
integrado no `main` por merge commit `58d80b8` em 2026-10-09T20:13:23Z. O check
do preview do Workers Builds (`npm ci && npm run verify`) já estava verde no PR.
O Workers Builds de produção publicou a versão
`3d19530f-17cd-44a9-bd45-8dc8f3c15500` às 20:14:43Z (conferido em
`wrangler deployments list`). `scripts/probe-production.mjs` 16/16 em verde
contra `tutoriais.epico.site` e o canary `workers.dev`. Nenhuma mudança de
conteúdo ou de comportamento do site: só dependências de build e o gate de
audit.

## Checkpoint de 2026-10-09: DOCS-15 (CORS estreito para a busca do painel)

Pedido da sessão Área de Clientes (`PANEL-01B`). A busca do painel em
`https://app.epico.site` lê o índice cross-origin e o navegador bloqueava a
leitura por falta de `Access-Control-Allow-Origin`. Medido antes de mexer:
`curl -sI -H 'Origin: https://app.epico.site'
https://tutoriais.epico.site/search-index.json` devolvia 200 sem nenhum header
`access-control-*`.

- Regra nova em `public/_headers` para `/search-index.json` apenas, com
  `Access-Control-Allow-Origin: https://app.epico.site`.
- Regra de CORS do acervo, vigente desde esta data: nenhum caminho tem
  `Access-Control-Allow-Origin`, exceto `/search-index.json`, onde o valor é
  exatamente `https://app.epico.site`. Isso substitui o "CORS sem ACAO aberto"
  dos checkpoints de 2026-09-10 e 2026-09-15. O motivo é o consumo cross-origin
  do índice pelo painel. A intenção da sonda se mantém: nenhuma política aberta
  em lugar nenhum.
- `scripts/check-publishing.mjs` passou a guardar a regra no `verify`. Oito
  casos de teste novos em `tests/publishing.test.ts` (fixture válida
  atualizada): índice sem a regra, valores `*`, outra origem, origem com barra
  final e `null` (os quatro valores em um `it.each`), CORS na regra global,
  CORS em outro caminho (inclusive com a origem do painel e nome de header em
  minúsculas) e `Allow-Credentials` no índice.
- `scripts/probe-production.mjs`: o check de CORS virou "sem ACAO aberto, só
  /search-index.json para o painel". Confere que `/`, `/busca/`, `/llms.txt` e
  `/sitemap-index.xml` seguem sem ACAO, que o índice responde exatamente a
  origem do painel, sem `Allow-Credentials`, e que o valor é fixo (pedindo com
  `Origin: https://example.com` a resposta continua com a origem do painel, não
  reflete). A sonda não tem teste unitário próprio no repositório, como as
  demais sondas de sessão, então a guarda testada é a do gate.
- Prova local contra `wrangler dev` servindo o `dist/` construído: o índice
  responde `Access-Control-Allow-Origin: https://app.epico.site` junto com os
  headers globais (CSP, nosniff, X-Frame-Options, HSTS), com origem estranha o
  valor continua o mesmo, e `/`, `/busca/`, `/llms.txt`, `/sitemap-index.xml`,
  `/robots.txt` e `/pagefind/pagefind.js` não têm nenhum `access-control-*`.
  `dist/_headers` idêntico a `public/_headers`.
- Sonda de produção ANTES do deploy: 15/16, falhando só no check de CORS com
  `/search-index.json ACAO "ausente"`, que é o estado esperado. Depois do
  deploy ela precisa fechar 16/16.
- Primeira rodada do gate, na base antiga (`774f412`): check (0 erros), lint e
  política de conteúdo, 205 testes (mais 1 `skipIf` de `anchor-copy`),
  contraste, build e publicação estática PASS. O passo `npm run audit` falhou
  com 11 advisories high publicados depois do verde de 2026-10-02. Nada foi
  commitado nem enviado, e nenhum arquivo de dependência foi alterado por
  esta mudança. Foi aberta uma sessão própria para as dependências.
- Essa outra sessão tratou o audit antes da integração desta: o PR #4 (merge
  `58d80b8`, no `main` e em produção 16/16) subiu wrangler 4.149.0, o override
  `sharp ^0.35.5`, markdownlint-cli2 0.23.3 e dois bumps pontuais, e reduziu
  os 11 high a 6 com raiz única no `braces` (GHSA-vfj7-8cjw-p6xm, sem versão
  corrigida). Por decisão do owner (opção A, checkpoint acima),
  `scripts/check-audit.mjs` aceita só esse advisory, nomeado. Não foi aberta
  nova sessão de dependências e nenhuma dependência foi tocada aqui.
- Segunda rodada, depois de `sync` com o `main` (`36cccc3`) e `npm ci` no
  runtime fixado (Node 24.20.0, npm 11.19.0): `npm run verify` exit 0. Check
  sem diagnósticos, lint e política PASS, 231 testes (os 223 do `main` mais os
  oito do `DOCS-15`), contraste, build de 29 páginas, publicação estática PASS,
  audit PASS com a exceção vigente do `braces` impressa e install scripts PASS.
  Os conflitos do sync ficaram só nos registros (`STATE.md` e `TASKS.md`),
  resolvidos mantendo as duas narrativas.
- Integração (por escolha do owner na sessão, "PR, merge e conferir produção"):
  PR #5 aberto com a cabeça `a1b5770`, check do preview do Workers Builds
  SUCCESS, merge commit `1a3d44b` no `main` em 2026-10-09T20:38:33Z. O Workers
  Build de produção terminou com sucesso e publicou a versão
  `0c099e23-0fe8-4274-9ca4-e6c3fe8c9f33` (deployment de 20:39:50Z, conferido
  em `wrangler deployments list`).
- Conferência em produção:
  - `curl -sI -H 'Origin: https://app.epico.site'
    https://tutoriais.epico.site/search-index.json` devolve
    `access-control-allow-origin: https://app.epico.site`, sem
    `Allow-Credentials`. Com `Origin: https://example.com` e sem `Origin` o
    valor é o mesmo, ou seja, fixo e não refletido. Os seis headers globais
    seguem no índice.
  - `/`, `/busca/`, `/llms.txt`, `/llms-full.txt`, `/sitemap-index.xml`,
    `/robots.txt`, `/pagefind/pagefind.js` e `/painel-epico-site/` com zero
    `access-control-*`.
  - `scripts/probe-production.mjs` 16/16, com o check de CORS novo em PASS.
  - Navegador real (browser embutido do app, mesmos parâmetros do `shell.js`:
    `mode: 'cors'`, `credentials: 'omit'`, `redirect: 'error'`,
    `referrerPolicy: 'no-referrer'`): em `https://app.epico.site` o `fetch`
    devolve 200, versão 1 e 27 entradas. Em `https://example.com` falha com
    `TypeError: Failed to fetch` e o `no-cors` volta opaco, que é a medição
    original do problema.
- Lado da Área de Clientes: o `wp eval-file tests/docs-links-probe.php` do
  `main` do plugin (via `studio wp --path=/Users/mac/Studio/app-epico-site`)
  passa nas seções 1 a 4 (os 21 destinos em 200), mas NÃO tem a seção 5: ela
  existe só no worktree `dreamy-germain-9cd360` da Área de Clientes (branch
  `claude/state-md-continuation-3d86fa`, ainda fora do `main` do plugin) e
  depende de `DocsSite::searchIndexUrl()`, que o plugin instalado não tem.
  As verificações da seção 5 foram reproduzidas à parte contra o índice vivo,
  todas OK: 200 sem redirect, `Access-Control-Allow-Origin` igual à origem do
  painel, `application/json`, 7.579 bytes sob o teto de 262.144, versão 1 com
  27 entradas, cinco chaves por entrada e caminho canônico, e todo `topic`
  entre as sete áreas. Nada foi escrito no workspace Área de Clientes. Resta
  àquela sessão rodar a seção 5 de verdade quando o código dela chegar ao
  `main`, e o WARN de ACAO que ela registrou deve vir OK.

## Checkpoint de 2026-10-10: DOCS-16 (vocabulário editorial e índice versão 2)

QA do owner na busca de tutoriais do painel: 14 de 20 perguntas comuns sem
resultado, porque a busca só achava palavras exatas do título e do resumo. O
owner escolheu "vocabulário + tolerância". O painel 0.137.0 já está em
produção com a busca tolerante e o leitor das versões 1 e 2. Este task publica
o lado do acervo: o vocabulário de cada guia e o índice versão 2.

- `src/lib/search-index.mjs`: `SEARCH_INDEX_VERSION = 2`, tetos novos
  `SEARCH_INDEX_MAX_KEYWORDS = 40` e `SEARCH_INDEX_MAX_KEYWORD_CHARS = 80`,
  barreira `keywordsViolations` compartilhada por produtor e consumidor,
  assinatura de entrada com seis chaves e barreira de caractere de controle
  ou bidi em todo campo de texto (mesmo conjunto que o leitor do painel
  recusa). Só o produtor cobra termo repetido sem acento e sem caixa. O
  consumidor desta página aceita só a versão 2: entrada v1 dentro de payload
  v2 é descartada, payload v1 é rejeitado inteiro.
- `src/content.config.ts`: `keywords: z.array(z.string()).default([])`. O
  schema apenas tipa e os tetos ficam no gerador, que falha o build com
  mensagem própria. `src/pages/search-index.json.ts` repassa a lista.
- `src/lib/search-client.mjs`: keywords entram na pontuação com peso 3, entre
  título (4) e descrição (2), como no painel. O resultado renderizado segue
  sem os termos.
- `scripts/probe-production.mjs`: o check do índice compara com
  `SEARCH_INDEX_VERSION`, roda o validador do consumidor sobre o índice vivo
  (zero descartes exigidos) e informa quantas entradas têm keywords.
  `scripts/check-publishing.mjs` não dependia da versão e não mudou.
- Vocabulário: o rascunho revisado pelo owner na sessão Área de Clientes
  (`tests/fixtures/docs-search-vocabulary-draft-2026-10-10.json` daquele
  workspace, só lido daqui) foi para o frontmatter dos 27 guias publicados,
  497 termos no total. Cada termo do rascunho foi conferido contra o texto do
  guia. Correções aplicadas:
  - `recursos-do-site`: saem "anúncios" e "AdSense". O grupo "Módulos de
    monetização" do guia é o tipo de conteúdo Serviços, não publicidade. Quem
    procura anúncios cairia num guia que não responde.
  - `gerenciamento`: sai "migrar", porque o guia não trata migração e diz que
    o backup cobre só as configurações do painel. Sai também "reset", que
    puxaria a lacuna "trocar a senha do painel" para o guia mais próximo.
  - `formatos-de-publicacao`: os três serviços na ordem canônica Site Núcleo,
    Site Horizonte, Site Fronteira (o lint de conteúdo também cobra).
  - `identidade-visual` e `suporte-e-propriedade`: saem "tipografía" e
    "garantía", iguais a "tipografia" e "garantia" sem acento. A barreira de
    duplicata do produtor teria falhado o build.
- `/painel-epico-site/configuracoes-do-blog/` (no rascunho, fora do índice
  vivo): o arquivo nunca foi commitado. Existe só como arquivo NÃO RASTREADO
  no checkout principal (`Produto/Docs`, data 2026-10-06), junto de uma edição
  também não commitada em `painel-epico-site/index.md` que insere a aba Blog
  como item 3 da lista. Por isso nunca chegou ao `main` nem à produção. Não foi
  publicado daqui: é trabalho de outra sessão, sem proveniência registrada, e
  depende da aba Blog estar no plugin do kit lançado. Quando entrar, a lista
  do rascunho para esse guia pode ir junto no frontmatter.
- Lacunas, não apontadas para guia nenhum (decisão de conteúdo do owner):
  pagamento por boleto, Pix, cartão ou parcelamento; SSL, HTTPS e certificado;
  esqueci a senha ou trocar a senha do painel; site lento, velocidade e
  desempenho; e-mail profissional no domínio do cliente. A revisão somou mais
  uma: anúncios e AdSense.
- Testes (301 no total, eram 231): `tests/search-index.test.ts` cobre o
  produtor (lista ausente ou não lista, tetos inclusivos de 40 termos e 80
  caracteres, termo vazio ou não texto, espaço nas pontas, sete casos de
  controle ou bidi, PII em termo nos quatro padrões, duplicata e a barreira
  nova em title e description) e o consumidor (entrada descartada inteira em
  14 formas hostis, versão 1 não se mistura nos dois sentidos).
  `tests/search-adversarial.test.ts` lê as keywords do frontmatter real e
  prova: artefato versão 2 com seis chaves por entrada, keywords 1:1 com o
  frontmatter, tetos e PII por termo, round-trip com zero descartes, todos os
  prefixos truncados rejeitados, orçamento de bytes com o vocabulário inteiro
  (14.932 bytes para 27 entradas, projeção linear para 200 entradas abaixo de
  256 KiB) e vocabulário no teto em 200 entradas estourando o serializador. A
  busca `/busca/` sobre o artefato real acha o guia certo para 14 consultas
  do conjunto de aceite e não acha nada para sete consultas das lacunas.
  `tests/search-client.test.ts` prova o peso 3 entre título e descrição.
- Catorze provas por mutação: treze derrubaram testes. A sobrevivente
  (juntar os termos com espaço antes do `includes`) é equivalente, porque
  token de consulta nunca tem espaço. A asserção que fingia cobrir isso saiu.
  Restauração conferida por SHA-256.
- Provas empíricas no build real (Astro): um guia com
  `"fale com equipe@epico.site"` nas keywords falha `astro build` com
  `keywords[3] contém possível PII (e-mail)`. Um guia com 49 termos falha com
  `keywords excede o teto de 40 termos: 49`. Os dois arquivos foram
  restaurados por checksum. O `dist/search-index.json` do build é idêntico
  byte a byte ao artefato que a suíte deriva do frontmatter.
- Sonda do painel ANTES do deploy (somente leitura, `studio wp eval-file
  .../Area-de-clientes/tests/docs-links-probe.php` em
  `/Users/mac/Studio/app-epico-site`): seção 5 com "version 1 with 27
  entries", "five version-1 contract keys" e o INFO de versão 1 sem keywords.
- Integração (pedido do owner: "PR, merge e conferir produção como no
  DOCS-15"): PR #6 aberto com a cabeça `292bc84`, base igual ao `main`
  (`95140b8`), check do preview do Workers Builds PASS, merge commit `ed1999a`
  em 2026-10-11T01:35:21Z (UTC, ainda 2026-10-10 no horário local). O Workers
  Build de produção publicou a versão `6e5fa55e-8902-43dd-a56c-2189d1760786`
  (deployment de 01:37:01Z, conferido em `wrangler deployments list`).
- Sonda de produção ANTES do deploy: 15/16, falhando só no índice com
  `version 1 (esperada 2)`, que era o estado esperado. Depois do deploy:
  `scripts/probe-production.mjs` 16/16, com o índice em "versão 2, 27
  entradas, 27 com keywords, bytes 1:1 com o dist" e o CORS do `DOCS-15`
  intacto.
- Conferência do lado do painel, somente leitura, com o mesmo comando de
  antes: seção 5 com `version 2 with 27 entries`, `every entry has exactly the
  six version-2 contract keys and a canonical path`, `INFO 27 of 27 guides
  carry editorial keywords`, corpo de 14.932 bytes, ACAO do painel OK, área de
  toda entrada no mapa fechado, nenhum WARN e `Success` no fim. Nada foi
  escrito no workspace Área de Clientes.
- Nota para a sessão do painel: "pix" casa com "pixel" nas duas buscas (na
  `/busca/` por substring, no painel pelo prefixo de três letras), então a
  lacuna de pagamento por Pix mostra os guias de Meta Pixel e código extra.
  `integracoes` já casava pelo resumo, que cita o Pixel. `codigo-extra` casa só
  pela keyword "pixel", que é legítima (o guia trata o consentimento de
  rastreadores e pixels).

## Checkpoint de 2026-10-10: DOCS-17 (busca `/busca/` tolerante como a do painel)

- `src/lib/search-client.mjs`: o filtro literal saiu. Entraram as funções puras
  do ranking do painel, copiadas regra por regra (`tokenizeQuery` com palavras
  de ligação e teto de 100 caracteres, `stemSearch`, `withinEdits` com
  transposição, `sharedPrefix`, `wordMatch` exportado para teste e a
  pontuação por raridade com limiar e bônus de título). Os campos de cada
  entrada são preparados uma vez por objeto validado (`WeakMap`), porque a
  página filtra a cada tecla sobre o mesmo índice. Nenhuma regex é construída
  a partir da consulta e o resultado renderizado continua sem keywords.
- Paridade medida por ferramenta de sessão: o trecho do `shell.js` do painel
  rodou num `vm` contra o `filterSearchEntries` do acervo, sobre o índice
  real, em 727 consultas (as 33 do conjunto de aceite, as lacunas, todos os
  497 termos de keywords, cada palavra de título e variações com plural, letra
  a menos e letras trocadas). As 727 devolveram a mesma lista na mesma ordem.
  Os rótulos de área que o painel usa em pt_BR são idênticos aos de
  `topics.mjs`. Num painel em inglês só o campo de área (peso 1) mudaria.
- Testes (339, eram 301): `tests/search-client.test.ts` cobre palavras de
  ligação nas três línguas com volta, letra solta, teto de caracteres, a
  escada de encontro em doze pares, tolerância a plural, metade, erro e
  ligação, palavra desconhecida que não esconde a resposta, palavra comum que
  não decide nem lista tudo, metacaracteres como separadores e bônus de
  título. `tests/search-adversarial.test.ts` roda as 33 consultas do conjunto
  de aceite sobre o artefato real (top três), nove consultas de lacunas sem
  resultado e um pior caso de 12 palavras longas quase iguais contra 200
  entradas com 40 keywords de 80 caracteres dentro do teto de um segundo.
- Dezesseis provas por mutação, todas derrubadas depois de um teste novo para
  o bônus de título, que tinha sobrevivido. Restauração conferida por SHA-256.
- Navegador real contra `wrangler dev` servindo o `dist/` com os headers de
  produção: "como aponto meu dominoi" lista 5 guias com os de domínio no topo,
  "how much does it cost" põe preços e hospedagem em primeiro, e não há erro de
  console, CSP incluída.
- Falsos positivos compartilhados com o painel, mantidos para as buscas
  concordarem e registrados para a sessão do painel: "parcelamento" está a
  duas edições de "cancelamento" e mostra os guias de cancelamento, e "pix" é
  prefixo de "pixel".
- `npm run verify` exit 0: check sem diagnósticos, lint e política PASS, 339
  testes, contraste, build de 29 páginas, publicação estática PASS, audit PASS
  com a exceção nomeada do `braces` e install scripts PASS.
- Integração por ordem do owner ("merge it and confirm production"): check do
  preview do Workers Builds PASS, base igual ao `main` (`a6dc9c3`), merge
  commit `bd4a186` em 2026-10-11T02:21:52Z (UTC, ainda 2026-10-10 no horário
  local). O Workers Build de produção terminou com sucesso às 02:27:09Z e
  publicou a versão `85209917-eaf5-4180-a1c5-e85a6c73db46`, conferida em
  `wrangler deployments list`. O build levou cerca de cinco minutos para
  aparecer no commit, mais que os dois minutos do `DOCS-16`.
- `scripts/probe-production.mjs` 16/16, com o índice em versão 2 e bytes 1:1
  com o `dist`.
- Navegador real em `https://tutoriais.epico.site/busca/`: "como aponto meu
  dominoi" dá 5 resultados com `/dominio-e-publicacao/conecte-seu-dominio/` em
  segundo lugar, atrás do índice da área. "my site is down" dá 4 resultados
  com o mesmo guia em segundo. "boleto" responde "Nenhum resultado" e mostra as
  áreas. Nenhum erro de console.

## Checkpoint de 2026-10-10: DOCS-18 (keywords de queda e prefixo a 0,7)

- `src/content/docs/dominio-e-publicacao/conecte-seu-dominio.md`: seis
  keywords novas depois de "downtime" ("down", "site down", "site is down",
  "website down", "offline", "site offline"). O guia passa a 28 termos e o
  acervo a 503. O guia já trata a queda: o resumo promete apontar o domínio
  "sem tirar o site do ar" e as keywords "site fora do ar", "site caiu" e
  "downtime" vinham do `DOCS-16`.
- Medido antes da mudança, sobre o índice vivo: "my site is down", "site
  down" e "website down" punham `/licencas-e-downloads/` em primeiro e o guia
  em segundo. "offline" e "site offline" não achavam nada. Só com as
  keywords, "my site is down" seguia em segundo, pela conta do fragmento no
  título (3,2 contra 3).
- `src/lib/search-client.mjs`: prefixo de palavra de 0,8 para 0,7, a única
  mudança do `shell.js` entre o painel 0.137.0 e o 0.137.1 (commit `8842f96`
  do plugin, lido sem escrever no workspace Área de Clientes). O comentário
  de `wordMatch` registra o porquê.
- Paridade medida por ferramenta de sessão: o trecho do `shell.js` 0.137.1
  rodou num `vm` contra o `filterSearchEntries` do acervo, sobre o
  `dist/search-index.json` novo, em 770 consultas (as 33 de aceite, as de
  queda, lacunas, todos os termos de keywords e variações de cada palavra de
  título). As 770 devolveram a mesma lista na mesma ordem.
- Testes (349, eram 339): `tests/search-adversarial.test.ts` exige o guia de
  domínio em primeiro para oito consultas de queda e a área de downloads em
  primeiro para "download". `tests/search-client.test.ts` modela o caso com
  duas entradas sintéticas e a escada passa a cobrar 0,7 no prefixo.
- Duas provas por mutação, as duas derrubadas: prefixo de volta a 0,8 (cinco
  testes falham) e as seis keywords removidas (sete falham). Restauração
  conferida por SHA-256.
- `npm run verify` exit 0: check sem diagnósticos, lint e política PASS, 349
  testes, contraste, build de 29 páginas, publicação estática PASS, audit PASS
  com a exceção nomeada do `braces` e install scripts PASS.
- Integração por ordem do owner ("o check passou, faça o merge e confira
  produção"): PR #8 com a cabeça `5e9b304`, base igual ao `main` (`60e3de7`),
  check do preview do Workers Builds PASS, merge commit `6562017` em
  2026-10-11T02:38:49Z (UTC, ainda 2026-10-10 no horário local). O Workers
  Build de produção publicou a versão `a6b98cb5-45fc-46f3-984d-1b559b626633`
  (deployment de 02:40:24Z, conferido em `wrangler deployments list`). O
  índice novo apareceu cerca de dois minutos depois do merge.
- `scripts/probe-production.mjs` 16/16, com o índice em versão 2, 27
  entradas, 27 com keywords e bytes 1:1 com o `dist` do `main` integrado. A
  paridade com o `shell.js` 0.137.1 refeita sobre o índice VIVO deu 770 de
  770 consultas iguais.
- Navegador real em `https://tutoriais.epico.site/busca/`: "my site is down"
  dá 4 resultados com `/dominio-e-publicacao/conecte-seu-dominio/` em
  primeiro, "site offline" dá só esse guia e "download" põe a área de
  downloads em primeiro. Nenhum erro de console.
- Para a sessão da Área de Clientes (não editado daqui): o índice v2 vivo já
  tem os termos de queda, então a recaptura em `tests/fixtures/` e a
  asserção de "my site is down" em primeiro no grupo H podem seguir.

## Checkpoint de 2026-10-24: DOCS-19 publicado e gate de dependências destravado

- O conteúdo do `DOCS-19` (`e778251`) e a seção Peso da fonte (`fe746e0`)
  estavam no `main` sem chegar à produção: o Workers Builds falhava em
  `Dependency audit` com cinco advisories high publicados depois do último
  deploy (2026-10-11). Reproduzido em cópia limpa por `git checkout-index` e
  `npm ci`.
- Correção só de dependências, sem exceção nova em `allowedAdvisories`:
  `markdownlint-cli2` 0.23.3 para 0.24.0 (traz `markdown-it` 15.0.3,
  GHSA-r7fv-28h4-cvq7 e GHSA-gfr2-rv44-r23c). Override aninhado
  `miniflare` para `undici` 7.30.1 (GHSA-xjj6-f33q-929c), porque até o
  `wrangler` 4.152.0, o mais novo, fixa `undici` 7.29.1 exato. No lockfile,
  dentro das faixas já declaradas: `undici` 8.12.3 (via `unifont`), `vite`
  8.3.5 (GHSA-587h-7wmj-h5pm) e `zod` 4.6.7 (GHSA-mrhx-c7xc-m3w5). O
  override de `smol-toml` 1.8.0 continua e o contrato da suíte segue igual.
- O alerta de install scripts sobre `esbuild@0.28.2` e `workerd@1.20261006.1`
  não se reproduziu em árvore limpa de verdade: era artefato da cópia com
  `node_modules` por symlink. `npm install-scripts ls` limpo nas duas cópias.
- O advisory do `braces` (GHSA-vfj7-8cjw-p6xm) foi retirado pelo GitHub
  ("Withdrawn Advisory") e saiu do relatório do `npm audit`. Na mesma
  sessão, por ordem do owner, a exceção saiu de `allowedAdvisories`, que
  fica vazio. O mecanismo de exceção nomeada continua no gate e na suíte:
  `tests/audit-gate.test.ts` cobre a lista vigente vazia (a cadeia do
  `braces` passa a reprovar) e testa passagem, expiração e falha fechada com
  uma lista de fixture no formato real. Prova por mutação: devolver a entrada
  do `braces` à lista derruba dois testes, restauração conferida por SHA.
  `npm ci && npm run verify` exit 0 em cópia limpa (350 testes, 1 pulado por
  depender do `dist`).
- `npm ci && npm run verify` exit 0 em cópia limpa: check sem diagnósticos,
  lint e política PASS, 348 testes (1 pulado por depender do `dist`),
  contraste, build de 30 páginas, publicação estática PASS, audit PASS e
  install scripts PASS. Restam 13 moderate e 3 low, abaixo do limiar do gate.
- Push de `ec8e7f8` no `main` por autorização do owner de 2026-10-24. O
  Workers Builds passou (check `completed success` às 20:26:00Z) e publicou
  a versão `7ccc279d-a0d3-4c7a-bcb7-753439d6a6ec` (deployment de
  2026-10-24T20:25:56Z). `probe-production.mjs` 16/16, com o índice em
  versão 2, 28 entradas, 28 com keywords e bytes 1:1 com o `dist`.
- Conferido em produção: `/painel-epico-site/configuracoes-do-blog/` 200 com
  as seções da aba Blog, `/painel-epico-site/identidade-visual/` com o H3
  "Texto sobre as cores da marca" sob "Cores da marca" e o H2 "Peso da
  fonte", e `/painel-epico-site/recursos-do-site/` com a remissão para
  `#carregamento-contínuo-de-posts`.

## Checkpoint de 2026-11-05: DOCS-20 (varredura do painel e paridade do índice)

- Ordem direta do owner: detectar funções e features do painel e dos blocos
  sem tutorial, escrever no acervo e manter o índice da Área de Clientes em
  paridade. Matriz de lacunas, método e limites em
  [`docs/qa-painel-tutoriais-2026-11-05.md`](docs/qa-painel-tutoriais-2026-11-05.md).
- Fonte: kit `epico-base` plugin 2.0.19 (commit `e696503b`), definições reais
  lidas somente leitura no WordPress local em `pt_BR`. O painel não foi aberto
  no navegador.
- Dois artigos novos: `painel-epico-site/seo-do-site` e
  `painel-epico-site/cabecalho-e-rodape`. Sete guias ampliados: Blog,
  Recursos (página de contato, vídeo flutuante, transição entre páginas, modo
  escuro como padrão, modelo de posts em páginas), Identidade visual
  (logotipo do modo escuro), Gerenciamento (ocultar dos buscadores),
  Integrações (e-mail transacional Resend), Captura de leads (exibição na
  barra lateral do blog) e Iscas (formulário do rodapé). Seções de módulos e
  blocos de seção que o painel oculta hoje foram removidas de Recursos e do
  guia de Captura. Entrada do painel (`index`) com onze abas e a tela
  Cabeçalho e rodapé. Proveniência atualizada. Nenhum slug existente mudou e os
  dois novos são permanentes.
- Dependência: o gate falhava no `npm audit` por um advisory high do `re2js`
  2.8.6 (cadeia `markdownlint`). Override aninhado
  `markdownlint` para `re2js` 2.8.8, sem exceção nova em `allowedAdvisories`.
- `npm ci && npm run verify` exit 0 em cópia limpa (Node 24.20.0, npm 11.19.0):
  350 testes (1 pulado, depende do `dist`), 32 páginas, audit e install
  scripts PASS. O índice sai em versão 2 com 30 entradas, 15 em
  `painel-epico-site`, todas com keywords. O alerta de install scripts no
  `node_modules` antigo do worktree é o mesmo artefato de 2026-10-24
  (`workerd`/`esbuild` abaixo do lockfile) e some com `npm ci`.
- Paridade com a Área de Clientes (`DocsSite::PANEL_PAGES`, workspace
  `Produto/Area-de-clientes`): o mapa tinha 12 guias e ganhou `blog`, `seo` e
  `header-footer`. Conferido por script: as 15 URLs do índice e as 15 do mapa
  são o mesmo conjunto. Os quatro smokes do plugin passam no Studio e o
  `phpcs` está limpo. Detalhe e ordem de entrega no histórico daquele
  workspace.
- Publicação: push de `f2d840d` no `main` por autorização do owner de
  2026-11-05. O primeiro build do Workers Builds (`a698696e`) falhou no
  teste `search-adversarial` "pipeline completo no teto de 200 entradas em
  tempo interativo" (1,28 s contra o teto de 1 s, suíte inteira em 6,95 s no
  worker contra 1,1 s local). Retry manual do owner passou (`2aadb2b7`).
  `probe-production.mjs` 16/16, índice versão 2 com 30 entradas (15 do
  painel) e os três guias do painel tocados respondendo 200. O
  `tests/docs-links-probe.php` da Área de Clientes passou contra o acervo
  vivo, sem FAIL nem WARN.
- Teste instável corrigido por ordem do owner: a sonda era declarada "não gate
  de performance" mas usava relógio de parede de 1 s; o teto passou a 10 s,
  que ainda reprova explosão de custo e tolera um worker lento.
- Ordem de entrega que vale daqui em diante: o acervo já está publicado, então
  a release do plugin com o mapa de 15 guias não causa 404.
- Pendências fora deste repositório, para a sessão do kit (sem escrita
  daqui): entradas do mapa fechado `wp/includes/fields/tutorial-links.php`
  para as seções novas, com as âncoras listadas no relatório de QA.
- Trabalho feito num worktree irmão (`epico-missing-tutorials-8cbfde`) por uma
  sessão que esgotou o limite; foi copiado integralmente para este worktree.
  O irmão permanece intacto.

## Checkpoint de 2026-11-05: DOCS-21 (plugin 0.170.3 e acervo)

- O WordPress local de `~/Studio/app-epico-site` informa o plugin
  `epico-client-area` ativo na versão 0.170.3. O commit `5157576` do plugin
  acrescentou ao mapa fechado `blog`, `seo` e `header-footer`, totalizando
  15 guias. O acervo `f2d840d` já os tinha publicado. Este checkout do Docs
  avançou por fast-forward de `0fb4743` a `358c559`, sem reescrever conteúdo.
- `tests/docs-links-probe.php`, executado no WordPress local contra
  `tutoriais.epico.site`, terminou sem FAIL nem WARN: entrada, cinco destinos,
  sete áreas e 15 guias responderam 200. O índice respondeu 200 com CORS
  restrito a `https://app.epico.site`, JSON versão 2, 30 entradas com as seis
  chaves do contrato, 30 com keywords e áreas conhecidas. A sonda comprova os
  links e o contrato de busca, mas não revisa visualmente cada artigo.
- A revisão dos commits 0.170.0 a 0.170.3 identificou uma lacuna editorial
  independente do mapa: a verificação em duas etapas opcional do Perfil,
  introduzida na 0.170.0, ainda não tem guia no acervo público. A decisão
  sobre criar um tutorial de conta, sua área e seu slug permanece aberta.
  Nenhuma página pública foi alterada neste checkpoint.
- Em cópia limpa, com Node 24.20.0, `npm ci` e `npm run verify` terminaram
  com exit 0: 350 testes, 32 páginas, política de conteúdo, build, audit e
  política de install scripts PASS. O checkout principal contém worktrees
  irmãos dentro de `.claude/`, que o glob de Markdown também alcança.

## Checkpoint de 2026-11-07: DOCS-22 (403 da CDN da Hostinger)

- Pedido da sessão do kit `epico-base`: builds parados por 403 intermitente
  da hCDN da Hostinger, classificados pelo motor como `host-cdn-block` em
  `core/scripts/wp-read.mjs` (commit `944eebcb` do kit, lido sem escrita).
- Artigo novo em
  `/dominio-e-publicacao/publicacao-falha-com-403-da-cdn-da-hostinger/`
  (slug permanente). O acervo não tem área de resolução de problemas e criar
  uma mexeria na allowlist de áreas que a sonda do painel confere, então o
  guia entrou em Domínio e publicação, ordem 4.
- Conteúdo: sintoma (rótulo "bloqueio da CDN da hospedagem", servidor hcdn e
  `x-hcdn-request-id`, no mesmo formato que o `wp-read.mjs` imprime), causa
  (desafio "Checking your browser" da hCDN a IPs de data center), solução
  recomendada (desativar a CDN), alternativa (nível de segurança Medium e
  depois Low) e último recurso (exceção para `/wp-json/*` e
  `/wp-content/uploads/*` pelo suporte). Os caminhos do hPanel foram conferidos
  em 2026-11-07 nos três artigos oficiais da Hostinger, todos em inglês:
  Websites, Manage site, Performance, CDN, Disable, e Manage, aba Security.
- Keyword "HTTP 403" e "HTTP" na descrição saíram: a redução de plural
  levava a lacuna editorial "https" a este guia e quebrava o teste de
  lacunas do `DOCS-16`.
- `npm run verify` exit 0 depois de `npm ci` no worktree (350 testes, 33
  páginas). O primeiro verify falhou só na política de install scripts porque
  o `node_modules` do worktree estava defasado do lockfile.
- Publicado pelo PR #9 (merge `e7ccdb2`). `probe-production.mjs` 16/16, o
  guia responde 200 e o índice vivo tem 31 entradas, todas com keywords. O
  link no painel do plugin (linha "CDN da hospedagem" do preflight) é
  trabalho da sessão do kit.

## Checkpoint de 2026-11-07: DOCS-23 (hero no light mode e FAQ da Hostinger)

- Ordem do owner: `filter: invert(1) hue-rotate(529deg)` em
  `.sl-container .hero img` somente no light mode, com o mesmo par de
  seletores `:root[data-theme='light']` e `[data-theme='light']` do tema.
  O teste de tema proibia qualquer `filter:` desde o primeiro passe do
  G-VISUAL (o logo usa tokens, sem filtro). A guarda passou a aceitar só este
  filtro, nesta regra.
- Pergunta nova no FAQ, "Por que a publicação do meu site falha com erro 403
  na Hostinger?", com resumo e link para o guia do `DOCS-22`, mais a entrada
  na lista de remissões. Sem keywords novas no FAQ, para o guia continuar em
  primeiro na busca.
- `npm run verify` exit 0 antes do commit (350 testes).
- Publicado pelo PR #10 (merge `9606b47`). `probe-production.mjs` 16/16, a
  pergunta nova aparece no FAQ ao vivo e o CSS servido traz a regra. No
  navegador, em light mode, a imagem do hero computa
  `invert(1) hue-rotate(529deg)`.

## Checkpoint de 2026-11-07: DOCS-24 (hover da sidebar na cor de destaque)

- QA do owner: `a:where(.astro-rmhv4bp6):hover` e `:focus` com
  `color: var(--sl-color-accent)`. A classe com hash é do `SidebarSublist`
  do Starlight e muda a cada versão, então a regra usa o seletor estável
  `#starlight__sidebar a:hover, #starlight__sidebar a:focus`, já usado pelo
  tema. Fica antes da regra de `[aria-current='page']`, que segue com a cor
  do item ativo por ser mais específica.
- Guarda nova em `tests/theme.test.ts`. `npm run verify` exit 0 (350 testes).
- Publicado pelo PR #12 (merge `b1e4444`). `probe-production.mjs` 16/16 e o
  CSS servido traz a regra. No navegador, com hover real num link da sidebar
  em dark mode, a cor computada passou a `rgb(128, 152, 246)`, que é o
  `--sl-color-accent` (`#8098f6`).

## Checkpoint de 2026-11-22: DOCS-25 (garantia de 30 dias)

- Fonte: rascunho dos termos do Site Horizonte e do Site Núcleo no Brain
  (cláusulas 1, 3, 5, 7 e 8), revisado pelo advogado e liberado pelo owner.
  Trechos ainda entre colchetes, como o suporte de 100 dias do Site Núcleo,
  ficaram fora.
- `suporte-e-propriedade.md`, seção "Como funcionam cancelamento e
  reembolso?": garantia incondicional de 30 dias contados da confirmação do
  pagamento, reembolso integral pelo botão da Área de Clientes antes ou
  depois da implantação, outros canais com comprovação de identidade, mesmo
  meio de pagamento, pedido inteiro com a Personalização WP, art. 49 incluído,
  reembolso automático do Site Núcleo incompatível, efeitos do reembolso
  (licença, suporte, atualizações, repositório, recursos na Cloudflare, DNS),
  Gestão WP com 7 dias e "além dos direitos previstos em lei" mantido.
- FAQ: pergunta nova "Como funcionam a garantia e o agendamento?" com link
  para a seção acima. O FAQ não fala de nota fiscal, então a nota ficou fora.
- Sem Spedy, Cal.com nem a ferramenta de geração estática no texto.
- `npm run verify` exit 0 com Node 24.20.0. Sem deploy: o merge do PR #15 é
  do owner.
- Complemento do mesmo dia: o owner confirmou que o Site Núcleo também tem
  100 dias de suporte e atualizações a partir do pagamento (cláusula 10 dos
  termos, Brain `d46503e` na branch `claude/master-plan-trilha-l`). A seção
  "Vocês oferecem suporte?" passa a citar os dois serviços, com o
  atendimento de chamados abertos no prazo e a renovação. O FAQ só remete à
  página, sem nomear serviço, e não mudou. `npm run verify` exit 0 (350
  testes).
- Publicado pelo PR #15 (merge `6687c55`). `probe-production.mjs` 16/16. Em
  produção, a página de suporte mostra "garantia incondicional de 30 dias" e
  os 100 dias do Site Núcleo e do Site Horizonte, e o FAQ mostra a pergunta
  nova.

## Checkpoint de 2026-11-22: DOCS-26 (agendamento depois da compra)

- Emenda I8 do owner: a compra não tem data. Depois do pagamento, o cliente
  agenda pela Área de Clientes. Fonte: Brain `5be6592` (branch
  `claude/master-plan-estado-d-e`) e cláusula 5 dos termos nessa versão.
- FAQ, "Como funcionam a garantia e o agendamento?": a data no pagamento deu
  lugar ao agendamento pela Área de Clientes, numa data livre dos 20 dias
  seguintes à confirmação do pagamento, em dias úteis. A troca até 48 horas
  antes foi mantida e passa a valer depois do agendamento. Sem alerta ao
  operador nem ferramenta de agenda no texto. A página de suporte não falava
  de data e não mudou.
- A janela segue a cláusula 5 (20 dias contados do pagamento). O ponto
  aberto da I8, em que o Cal.com conta a janela a partir do agendamento,
  pode mudar esse texto.

## Checkpoint de 2026-11-23: DOCS-26 em produção

- PR #17 mergeado no `main` (`021a9fa`). Em produção, `/perguntas-frequentes/`
  diz "depois do pagamento, você agenda a implantação pela Área de Clientes",
  numa data livre dos 20 dias seguintes à confirmação do pagamento.
  `probe-production.mjs` 16/16 (Node 24.20.0).
- O ponto aberto da I8 foi decidido pelo owner em 23/11 (Brain `31a9356`): a
  janela conta da confirmação do pagamento, como o FAQ já diz. A frase dos 20
  dias não muda.
- A mesma decisão criou a cláusula 5.5 dos termos (sem agendamento até o 20º
  dia, reembolso integral automático), que a resposta sobre garantia e
  agendamento ainda não menciona. Vira o `DOCS-28` (o `DOCS-27` foi usado
  pelas respostas do owner de 23/11, PR #21).

## Checkpoint de 2026-11-23: DOCS-28 (sem agendamento, reembolso automático)

- Fonte: cláusula 5.5 de `06-Product/termos-site-horizonte-nucleo-rascunho.md`
  no `main` do Brain (`31a9356`). Se o cliente não agendar até o 20º dia
  corrido depois da confirmação do pagamento, o pedido é reembolsado
  integralmente, de forma automática.
- FAQ, "Como funcionam a garantia e o agendamento?": uma frase nova depois da
  troca de data. O resto do parágrafo não muda. `lastReviewed` 2026-11-23.
  A resposta "E se eu precisar de um plugin específico?" (`DOCS-27`) já cita
  o reembolso automático de passagem, e as duas respostas ficam coerentes.
- Fora do escopo: a falta na data marcada (cláusula 5.6, uma remarcação
  automática e depois reembolso) segue sem menção no FAQ, como antes da I8.

## Checkpoint de 2026-11-30: DOCS-29 (operação do dia a dia)

- Ordem direta do owner: guia simplificado de operação em Primeiros passos.
  Slug permanente `/primeiros-passos/operacao-do-dia-a-dia/`, ordem 3 na
  sidebar, com link a partir da introdução da área.
- Conteúdo: WordPress nos bastidores e site estático na Cloudflare,
  publicação que leva alguns minutos com a versão anterior no ar, todas as
  entradas do menu Épico Site (Configurações, Cabeçalho e rodapé, Ofertas,
  Todos os leads, Todas as iscas e Licença), link para o painel e sobrescrita
  por conteúdo no editor (Padrão do painel, Ativado, Desativado, Código extra
  e comentários), plugins que não funcionam no modelo com encaminhamento ao
  suporte, e blocos permitidos nos posts com a lógica da projeção estática
  (Oferta, Caixa flutuante, grupo e blocos de post).
- Fonte: plugin 2.2.15 do kit epico-base, commit
  `bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1`, registrado em
  `docs/provenance.md`. O menu **Ofertas** e a **Caixa flutuante** não tinham
  menção no acervo até aqui. Nenhum tutorial dedicado foi criado para eles.
- `npm run verify` exit 0 (367 testes, 34 páginas). PR #26 integrado por
  ordem do owner (merge `a7cef9b`). Produção serve `a7cef9b` pelo Workers
  Builds, e `probe-production.mjs` passa 19/19 num checkout limpo do mesmo
  commit (sitemap com 33 URLs e `search-index.json` com 32 entradas, 18.934
  bytes, 1:1 com o dist). A página responde 200 com as sete seções, a
  introdução de Primeiros passos traz o link e o índice tem a entrada.

## Checkpoint de 2026-11-30: DOCS-30 (Ofertas e Caixa flutuante)

- Ordem direta do owner: dois tutoriais, com passo a passo de criar,
  personalizar e inserir no post.
- `/painel-epico-site/ofertas/` (ordem 7.5): quem cria e quem insere, as
  quatro abas da oferta (Texto, Mídia, Ações, Design) com limites e campos
  obrigatórios do contrato, o bloco Oferta (só em posts e páginas, direto no
  corpo, Largura ampla), avisos do editor, coluna Em uso e a trava que impede
  tirar do site uma oferta em uso.
- `/editar-seu-site/caixa-flutuante/` (ordem 3): inserir pelas variações
  esquerda e direita, conteúdo fixo (parágrafo, título, imagem e lista),
  troca de lado e de cores, largura fixa a partir de 768 px e coluna cheia
  abaixo disso, Desagrupar.
- Ofertas ficou na área do painel por ser uma tela do menu Épico Site. O
  mapa fechado `DocsSite::PANEL_PAGES` da Área de Clientes não tem a entrada
  nova. Isso não quebra a sonda do painel, e a inclusão é decisão da sessão
  da Área de Clientes.
- Links a partir do guia do dia a dia, da introdução do painel e da
  introdução de Editar seu site. Proveniência em `docs/provenance.md`.
- `npm run verify` exit 0 (367 testes, 36 páginas). PR #28 integrado por
  ordem do owner (merge `302e936`, que também fecha o PR #27 do registro do
  DOCS-29). Produção serve `302e936` pelo Workers Builds, e
  `probe-production.mjs` passa 19/19 num checkout limpo do mesmo commit
  (sitemap com 35 URLs e `search-index.json` com 34 entradas, 20.186 bytes,
  1:1 com o dist). As duas páginas respondem 200 com todas as seções, estão
  no índice e recebem links do guia do dia a dia e das duas introduções.

## Checkpoint de 2026-11-30: DOCS-31 (painel no plugin 2.2.15)

- Ordem direta do owner: atualizar os guias do painel para o plugin 2.2.15.
- Fonte: kit epico-base, commit `bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1`,
  árvore limpa, intervalo `e696503b..bc9dc8e1` (352 commits). Definições
  reais lidas no WordPress local do kit em pt_BR, somente leitura, mais a
  diferença dos catálogos pt_BR (220 textos novos, 11 removidos).
- SEO: Negócio local, Padrões do site, Página inicial, Aparência na busca em
  posts, páginas, categorias e tags.
- Blog: Abertura do blog (Padrão ou Hero) e imagem do cabeçalho com cor de
  sobreposição e remoção seletiva.
- Recursos: remover metadados em páginas, cor e imagem do cabeçalho por
  conteúdo, áudio personalizado na leitura em voz alta, Modo Zen, Loja
  online no contato e Página de agradecimento. Captura e rodapé registram
  que a página de agradecimento passa à frente do desfecho global.
- Identidade visual sem o interruptor Ativar animações e com o
  comportamento do ícone inválido. Publicação com Verificações. Gerenciamento
  com assistentes de IA e atualização automática. Cabeçalho com cor por
  grupo de submenu. Suporte com os links novos. Guia do dia a dia com o
  aviso de Adicionar plugin e a Aparência na busca.
- Matriz em `docs/qa-painel-tutoriais-2026-11-30.md`, proveniência em
  `docs/provenance.md`. Âncoras novas conferidas no dist.
- `npm run verify` exit 0. PR #30 integrado por ordem do owner (merge
  `66e72bb`). Produção serve `66e72bb` pelo Workers Builds, e
  `probe-production.mjs` passa 19/19 num checkout limpo do mesmo commit. As
  dez páginas alteradas respondem 200 com as seções novas.

## Checkpoint de 2026-12-07: DOCS-32 (Anúncios)

- Pedido direto do owner, no QA do cadastro de anúncios do plugin 2.4.6: o
  campo Imagem do Banner próprio aponta para um tutorial com as dimensões por
  área.
- `/painel-epico-site/anuncios/` (ordem 7.6): onde fica o cadastro, título
  interno, tipo e campo Pausado, os tipos Banner próprio, Link de afiliado
  (Amazon Brasil e Hotmart) e redes (AdSense, Google Ad Manager, Taboola,
  Outbrain, MGID, aguardando homologação, código colado nunca salvo), estados
  e prontidão na lista, e a seção "Imagem do banner" com os formatos padrão do guia de
  tamanhos do Google AdSense (Billboard, Leaderboard, Medium e Large
  Rectangle, Half Page, Large Mobile e Mobile), por correção do owner que
  descartou as dimensões derivadas do layout.
- Endereço fixo: o plugin linka para
  `/painel-epico-site/anuncios/#imagem-do-banner`. Título e slug da seção não
  mudam sem avisar a sessão do kit (mapa `tutorial-links.php` e sonda).
- A escolha do local chega numa próxima versão do plugin. O guia diz isso sem
  descrever a tela nem dar data.
- A lacuna editorial "anúncios e AdSense" do `DOCS-16` fica fechada:
  `adsense` saiu da lista de lacunas de `tests/search-adversarial.test.ts` e
  entrou nas buscas que põem o guia certo em primeiro, com `anúncios`.
- A keyword `anuncio` saiu de Ofertas e foi para Anúncios. Link a partir da
  introdução do painel. Proveniência em `docs/provenance.md`.
- Gate de dependências: um advisory high novo do `ws` 8.21.0
  (GHSA-37g9-w4hg-h9qr, via `wrangler` → `miniflare`) derrubava o `verify` já
  no `main`. Corrigido com o override `miniflare.ws` 8.23.1, no mesmo padrão
  do `miniflare.undici`, sem exceção nova. Sobram só os 4 low do `katex`, já
  aceitos.
- `npm run verify` exit 0 depois de `npm ci` limpo (368 testes, 37 páginas).
  No build, `dist/painel-epico-site/anuncios/index.html` tem
  `<h2 id="imagem-do-banner">` e o link para o guia do Google.
- Publicado por ordem do owner em 2026-12-07: PR #32 integrado (merge
  `25abe94`), Workers Build verde, produção serve `25abe94` e
  `probe-production.mjs` passa 19/19 num checkout limpo do mesmo commit
  (sitemap 36 URLs e `search-index.json` com 35 entradas, 21.407 bytes, 1:1
  com o dist). `/painel-epico-site/anuncios/` responde 200 com
  `id="imagem-do-banner"`, a introdução do painel tem o link e o índice tem a
  entrada.
- Atualização do mesmo dia, pedido do owner via sessão do kit: o Banner
  próprio ganhou o campo **Formato** (commit `23c12c0f` do kit, ainda não
  lançado). O guia descreve o campo, a regra de proporção e tamanho mínimo da
  imagem, o estado "Campos a corrigir", a imagem para celular só nos formatos
  largos e o tamanho na lista, e avisa que o campo chega na próxima versão.
  Large Leaderboard 970 × 90 entrou na linha do topo e final. Título e âncora
  `#imagem-do-banner` mantidos.
- Segunda rodada de QA do owner (commit `b60c9758` do kit, também na próxima
  versão): a orientação por área do campo Formato foi para o ícone de ajuda,
  com o link "Veja o guia completo das imagens de anúncio" abaixo do campo,
  a prévia da imagem com a proporção do formato (faixas indicam proporção
  errada, celular com 320 px) e o campo **Destino** no lugar de Link
  (página do site com `/` ou endereço com `https://`, `http://` deixa o
  anúncio com "Campos a corrigir"). O aviso de próxima versão cita os três.

## Checkpoint de 2026-12-07: DOCS-33 (anúncios sem redes)

- Decisão do owner: os anúncios de rede não aparecem para ninguém antes de
  prontos, então o guia público não fala deles. Saíram de
  `painel-epico-site/anuncios` a seção de redes, as menções a AdSense,
  Google Ad Manager, Taboola, Outbrain, MGID e homologação, e as keywords
  dessas redes. O guia cobre só Banner próprio e Link de afiliado. A
  citação ao guia de tamanhos do Google AdSense fica como fonte dos formatos.
- Prontidão citada no guia: **Pronto** e **Campos a corrigir** (no lugar de
  "com pendência"). A introdução do painel deixou de citar redes.
- A lacuna editorial do `DOCS-16` volta a valer para o AdSense: `adsense`
  voltou à lista de lacunas de `tests/search-adversarial.test.ts`, e
  `anúncios` segue apontando para `/painel-epico-site/anuncios/`.
- O que o `DOCS-32` registrou sobre redes e sobre a lacuna fechada fica
  superado por este checkpoint.
- Publicado por ordem do owner em 2026-12-07: PR #34 integrado (merge
  `afc8736`), Workers Build verde, produção serve `afc8736` e
  `probe-production.mjs` passa 19/19 num checkout limpo do mesmo commit.
  `/painel-epico-site/anuncios/` responde 200 com `id="imagem-do-banner"`,
  sem citar as redes, e a introdução do painel também não as cita.

## Checkpoint de 2026-12-07: DOCS-34 (aviso do Destino)

- A sessão do kit conferiu no código da 2.4.6 (`wp/includes/ads/runtime.php`
  e `model.php` do `epico-base`): o campo do Banner próprio já se chama
  **Destino** e aceita uma página do site começando com `/` ou um endereço
  `http://` ou `https://`. Formato e prévia no tamanho do formato não existem
  na 2.4.6. O aviso do `DOCS-32`, que dizia "Link" e "só https", era
  inferência deste acervo e estava errado.
- Novo aviso: na 2.4.6 o Destino aceita `/`, `http://` e `https://`, e Formato
  e prévia ainda não aparecem. Na próxima versão (sem número nem data), o
  Destino aceita só páginas do site ou `https://`.
- A prévia passa a ser descrita com a proporção do formato, encolhendo para
  caber na coluna dos campos, sem prometer a largura do formato.
- A sessão do kit avisa quando a próxima versão sair, para o aviso sair do
  guia.
- Publicado com confirmação do owner nesta sessão em 2026-12-07: PR #36
  integrado (merge `ea2e1bb`), Workers Build verde, produção serve `ea2e1bb`
  e `probe-production.mjs` passa 19/19 num checkout limpo do mesmo commit.
  `/painel-epico-site/anuncios/` responde 200 com `id="imagem-do-banner"`, o
  aviso novo da 2.4.6 e a prévia que encolhe para a coluna, sem o texto
  antigo do campo "Link".
