# Contexto do projeto — SEO e GEO

Camada de configuração desta skill. O `SKILL.md` descreve o método das cinco camadas para qualquer site; aqui fica o que
é do seu. Preencha no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`); o que faltar, o agente pergunta na hora.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | `brand_name` nos relatórios e na checagem de menções | Empresa Exemplo | sim |
| `marca.site` | URL de partida das auditorias | https://exemplo.com | sim |
| `marca.config_visual` | `marca.json` para tema do relatório (ver `assets/`) | `marca.json` | não |
| `mercado.paises` / `mercado.idioma` | localização, idioma do entregável e leitura dos scores de menção por mercado | Portugal; pt-PT | sim |
| `mercado.segmento` | `business_type` (clínica, loja, SaaS, escola, agência) e escolha dos benchmarks | clínica odontológica | sim |
| `canais.cms` / `canais.cms_conector` | onde gravar meta, redirect e schema (sempre com pergunta antes) | WordPress; Shopify; site estático | sim, para gravar |
| `dados.analytics` | conversão por página de entrada (camada SXO) | GA4 | recomendado |
| `operacao.repositorio_ativos` | onde ficam relatórios e baselines | pasta `ativos/seo/` | recomendado |
| `operacao.regras_do_projeto` | guardrails de mudança em produção | arquivo de regras | não |
| `seo.console_de_busca` | fonte das impressões, cliques, CTR e posição | Google Search Console, Bing Webmaster | sim (sem ele, toda recomendação é hipótese) |
| `seo.diagnostico_de_referencia` | análise já feita que orienta prioridades (caminho e data) | `seo/PLANO-DE-MELHORIA.md` | recomendado |
| `seo.mapa_de_palavras` | mapa de palavras-chave com status de produção e URL | planilha com colunas keyword, URL, `gerado` | recomendado |
| `seo.plugin` | plugin de SEO do CMS e o corte de nota adotado | Rank Math, corte 80 | não |
| `seo.politica_crawlers_ia` | decisão explícita sobre permitir ou bloquear crawlers de IA | permitir todos; bloquear treinamento | sim, antes de mexer em `robots.txt` |
| `seo.llms_txt` | onde mora a fonte versionada do `llms.txt` (e se o site já o serve) | `seo/_curadoria.md` | não |
| `seo.suites` | suítes de SEO e GEO instaladas | nenhuma | não |

Campos novos, criados para esta skill (grupo `seo`): `seo.console_de_busca`, `seo.diagnostico_de_referencia`,
`seo.mapa_de_palavras`, `seo.plugin`, `seo.politica_crawlers_ia`, `seo.llms_txt`, `seo.suites`.

## Sem o campo

- Sem `seo.console_de_busca` e sem diagnóstico anterior: toda prioridade é **hipótese** e se declara assim; peça o export do console antes de priorizar.
- Sem `seo.mapa_de_palavras`: consulte o espelho do site ou o CMS por slug e sinônimos antes de propor página nova; ofereça montar o mapa.
- Sem `seo.politica_crawlers_ia`: pergunte; nunca bloqueie nem libere crawler de IA por conta própria.
- Sem `canais.cms_conector`: entregue a mudança como diff ou lista (URL, campo, valor) para o responsável aplicar.
- Sem `seo.suites`: use o método das referências e as ferramentas do console; sugira a suíte quando a tarefa for de auditoria completa.
- Sem `marca.config_visual`: o relatório usa a paleta neutra de `assets/geo-report-tema.css`.

## Diagnóstico por camada (preencher)

Antes de abrir qualquer ferramenta, leia o número do console de busca por área do site. Ele diz qual camada está travando. Preencha
uma linha por área relevante (ex.: catálogo, blog, glossário, páginas de serviço, ferramentas):

| Área | Número medido (período) | Camada que está travando | O que isso manda fazer |
| --- | --- | --- | --- |
| [área] | [impressões, cliques, CTR, posição] | [SEO / AEO / GEO / AIO / SXO] | [ação priorizada] |

Padrões de leitura que se repetem em sites de conteúdo:

- **Muita impressão, CTR baixíssimo, página no top 10 sem clique** → **AEO**: a resposta é dada sem o clique. Mexa em título e no primeiro bloco (resposta objetiva com fonte, 130 a 170 palavras num verbete ou página de definição).
- **Páginas que concentram os cliques e já recebem o tráfego** → **SXO**: o que decide é o que acontece depois do clique (ação pretendida, jornada, teste de conversão). Mexida aqui tem impacto imediato: cuidado redobrado.
- **Volume grande de artigos com pouco clique e canibalização** → **SEO**: consolidar (301 + fusão) e atualizar antes de publicar mais. Redirect e consolidação de conteúdo canibalizado costumam ser a alavanca mais barata.
- **O tema é seu e a IA cita concorrente** → **GEO**: citabilidade por página nos artigos-pilar; medir com consulta real registrada, não só com score.
- **A IA erra o que a marca faz ou confunde com outra** → **AIO**: consistência de nome e descrição nos perfis, `sameAs` no schema, presença onde a conversa do mercado acontece.

## Ativos e fontes do projeto (preencher)

| Ativo | Caminho | Regra |
| --- | --- | --- |
| Mapa de palavras-chave | [caminho] | keyword nova entra aqui; antes de propor página, confira se já tem URL |
| Linkagem interna (CSV de autolink) | [caminho] | regenerar a partir dos slugs reais; link quebrado em massa invalida o arquivo |
| `llms.txt` / `llms-full.txt` | [caminho da fonte versionada] | arquivos gerados: edite a fonte (curadoria) e regenere; o que o site serve pode vir de um plugin e trocar exige desligar a geração dele |
| `robots.txt` | [onde se edita: plugin, arquivo, painel] | a cópia em disco é linha de base para comparar, não fonte |
| Guias-pilar | [URLs] | alvo preferencial de link interno de apoio |
| Espelho local do site | [caminho] | busca offline de duplicidade e canibalização: termo técnico, tradução e sinônimo |
| Auditorias anteriores | [caminho] | leia antes de repetir (GEO, meta description, benchmarks, plano de expansão) |

Atenção: conexões a bancos de dados e pastas com credenciais não entram no contexto; leia só o que é dado, nunca o arquivo de chave.

## Nota do plugin de SEO (se `seo.plugin` estiver preenchido)

Método: [`nota-rank-math.md`](nota-rank-math.md). Registre aqui só o que é do seu site: onde estão os scripts de recálculo e de auditoria,
a última auditoria e o backlog. Pontos que costumam valer em qualquer site:

- **A nota não se recalcula quando o campo muda por API** (REST, conector, CLI). Depois de qualquer lote em keyword, título, description, alt ou conteúdo, rode o recálculo do plugin.
- **Conteúdo com texto em campo personalizado ou construtor de página:** o plugin analisa só o corpo do post; simule antes de mudar a opção de campos por tipo. O que costuma resolver é uma abertura curta no corpo começando pela keyword e um H2 com ela.
- **Notícias ou posts gerados em lote:** keywords geradas cortando o título saem ruins; revise antes de gravar.
- **Alt das imagens de destaque** com o prompt de geração (em inglês, longo) em vez de descrição com a keyword: corrija em lote.
- **Keyword ≠ verbete:** se o termo curto é um verbete do glossário, deixe-o para o verbete e use uma keyword mais longa no artigo, para não canibalizar.

## Entregável padrão de uma análise

Tabela com: URL · problema observado · evidência (dado do console ou achado técnico) · ação · impacto esperado · esforço · reversível?. Termine com
o que **não** foi verificado. Nunca declare "otimizado" sem reler a página publicada. Guard-rails e padrão de lote: as regras do projeto
(`operacao.regras_do_projeto`), se houver.

## Pesquisas e protocolos

Registre aqui panoramas de mercado, pesquisas do setor e protocolos de evidência que o projeto adota (com data e fonte). Valores não se copiam
para a skill; consulte e verifique a edição pertinente na origem, sem generalizar percentuais nem prometer citação.
