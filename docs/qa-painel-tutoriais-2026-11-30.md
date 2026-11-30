# Atualização dos guias do painel para o plugin 2.2.15 (2026-11-30)

Ordem direta do owner (`DOCS-31`): atualizar os guias do painel do plugin
2.0.19, referência da revisão `DOCS-20`, para o plugin 2.2.15.

## Fonte e método

- Kit `Produto/Kits/epico-base`, plugin 2.2.15, fonte Git
  `bc9dc8e1ff20690364c8813dc7e2c6e6ae2770c1`, árvore limpa. Intervalo
  conferido desde a revisão anterior: `e696503b..bc9dc8e1`, com 352 commits.
- Definições reais lidas no WordPress local do kit (`~/Studio/epico-site`,
  plugin por symlink) com `switch_to_locale('pt_BR')` e contexto de admin,
  somente leitura: o filtro `rwmb_meta_boxes` devolveu 52 caixas (as abas do
  painel, as caixas do editor, o perfil do usuário, as partes do site, a
  oferta e o Hero), e `epico_editor_sidebar_registry()` devolveu os 34 campos
  da lateral do editor.
- Diferença dos catálogos `epico-base-pt_BR.po` entre os dois commits: 220
  textos novos e 11 removidos. Cada texto novo foi cruzado com o acervo e
  conferido no código-fonte (docblocks, regras de visibilidade e ordem de
  desfecho dos formulários).
- Nenhum valor salvo foi exportado. A lista de usuários do seletor de perfil
  (com e-mails) apareceu na leitura e foi descartada, sem entrar no acervo.

## Mudanças documentadas e destino

| Mudança no kit | Origem no kit | Destino no acervo |
| --- | --- | --- |
| Tipo **Negócio local** e seção com telefone, endereço e horários | `includes/seo-local-business.php`, `settings/seo.php` | `seo-do-site#negócio-local` |
| **Padrões do site** (separador e ordem do título, imagem padrão de compartilhamento) e **Página inicial** | `includes/seo-site.php`, `settings/seo.php` | `seo-do-site#padrões-do-site`, `seo-do-site#página-inicial` |
| **Aparência na busca** por post e página, com noindex fora do sitemap | `includes/seo-page.php`, `includes/editor-sidebar.php` | `seo-do-site#aparência-na-busca-de-cada-conteúdo` |
| Aparência na busca por categoria e tag | `includes/seo-term.php` | `seo-do-site#categorias-e-tags` |
| **Abertura do blog** Padrão ou Hero, editor próprio e ativação | `includes/blog-opening.php`, `includes/blog-listing.php`, `settings/blog.php` | `configuracoes-do-blog#abertura-do-blog` |
| Imagem do cabeçalho do blog com **Cor de sobreposição** e **Remoção seletiva** | `settings/blog.php` | `configuracoes-do-blog#imagem-de-fundo-do-cabeçalho` |
| **Remover metadados do post em páginas** | `includes/post-structure.php` | `recursos-do-site#estrutura-do-post` |
| Imagem e cor do cabeçalho por conteúdo no editor | `includes/editor-sidebar.php` | `recursos-do-site#estrutura-do-post` |
| **Áudio personalizado** e **Arquivo da narração** por post | `includes/read-aloud.php` | `recursos-do-site#leitura-em-voz-alta` |
| Modo Zen devolve os controles só ao rolar para cima | `settings` Recursos, Experiência | `recursos-do-site#experiência-de-leitura` |
| Tipo **Loja online** nos dados de contato e opções do editor da página de contato | `includes/contact-page.php` | `recursos-do-site#informações-de-contato-e-mapa` |
| **Página de agradecimento** com textos por origem | `includes/thanks-page.php` | `recursos-do-site#página-de-agradecimento` |
| Página de agradecimento passa à frente do desfecho global | `ui/epico-base/src/components/ui/CaptureForm.astro`, `core/src/lib/capture-form-controller.ts` | `captura-de-leads#o-que-acontece-depois-do-envio`, `cabecalho-e-rodape#rodapé` |
| Interruptor **Ativar animações** removido, movimento segue o aparelho | `settings/branding.php` (commit `cbfebe03`) | `identidade-visual#identidade-e-comportamento`, `recursos-do-site#transição-entre-páginas` |
| Ícone do site inválido publica sem ícone e edição pequena é recusada | `includes/favicon.php` | `identidade-visual#identidade-e-comportamento` |
| **Verificações de publicação** (bloqueio e aviso) | `includes/preflight.php` | `publicacao-do-site#verificações-de-publicação` |
| **Operar por assistentes de IA** | `settings/management.php`, `includes/abilities*.php` | `gerenciamento#operar-por-assistentes-de-ia` |
| **Atualizar este plugin automaticamente** e avisos do host | `includes/auto-update-opener.php`, `settings/management.php` | `gerenciamento#atualizar-este-plugin-automaticamente` |
| **Cor de fundo do submenu** por grupo | `includes/shells/*` | `cabecalho-e-rodape#ações` |
| Botões da aba Suporte apontam para este acervo e para os serviços | `settings/support.php` | `suporte-e-licenca#tutoriais` |
| Aviso em **Plugins → Adicionar plugin** | `includes/plugin-install-notice.php` | `primeiros-passos/operacao-do-dia-a-dia#plugins-no-wordpress` |

## Fora do escopo

- Seção **Conexão** da aba Publicação: aparece só para a conta do operador e
  some para os administradores do cliente. Sem tutorial público.
- Ofertas e Caixa flutuante: já cobertas pelo `DOCS-30` contra o mesmo
  commit.
- Design pack, abilities internas, versionamento de assets e correções de
  segurança sem efeito visível no painel.

## Pontos para a sessão do kit (sem escrita daqui)

- O rótulo da personalidade tipográfica personalizada sai sem tradução
  (`Custom (choose each role)`) no WordPress local. O acervo segue usando
  **Personalizado**.
- O tooltip do backup em Gerenciamento diz que o backup inclui os segredos,
  enquanto o campo de exportação e o código substituem as credenciais por
  marcadores. O acervo segue o comportamento do código.
- O mapa fechado `wp/includes/fields/tutorial-links.php` pode ganhar as
  âncoras novas desta publicação, como `seo-do-site#negócio-local`,
  `configuracoes-do-blog#abertura-do-blog`,
  `recursos-do-site#página-de-agradecimento`,
  `publicacao-do-site#verificações-de-publicação` e
  `gerenciamento#atualizar-este-plugin-automaticamente`.
