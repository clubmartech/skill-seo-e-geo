# seo-e-geo

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Visibilidade em busca nas cinco camadas — SEO (ranking), AEO (resposta direta, snippet, PAA, voz), GEO (citado por ChatGPT, Perplexity, Gemini, AI Overviews), AIO (marca como entidade) e SXO (pós-clique que converte): diz qual camada está quebrada e qual suíte ou skill resolve cada item.

**Quando usar.** Use para "SEO", "AEO", "GEO", "AIO", "SXO", "keyword", "meta description", "linkagem interna", "featured snippet", "schema", "llms.txt", "robots.txt", "Search Console", "canibalização", "nota Rank Math", "aparecer no ChatGPT", "citabilidade", "entidade", "auditoria SEO", "sitemap", "redirect".

**Quando não usar.** NÃO use para escrever o conteúdo (`redacao-editorial`) nem gravar meta ou schema no CMS (`site-wordpress`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe o site, o mercado e o plugin de SEO em uso no contexto do projeto.
2. Peça o diagnóstico por camada (SEO, AEO, GEO, AIO, SXO) ou por URL.
3. Se houver suíte de auditoria instalada, use-a para medir; a skill decide o que vira tarefa.
4. Revise em 30, 60 e 90 dias comparando janelas equivalentes.

## Exemplo

**Pedido ao agente:**

> Meu blog sobre jardinagem no México perdeu tráfego depois de uma atualização do buscador. O que fazer?

**O que você recebe:**

Protocolo de leitura: não mexer durante a implantação, anotar datas e comparar janelas equivalentes por tipo de busca.
Diagnóstico por camada com a quebra mais provável.
Lista priorizada de páginas para atualizar, com resposta direta no primeiro bloco e entidades nomeadas, e revisão em 90 dias.

## O que vem no repositório

```
SKILL.md
assets/
  geo-brand.modelo.json
  geo-report-tema.css
references/
  aeo-resposta-direta.md
  aio-presenca-em-modelo.md
  camadas-de-visibilidade.md
  contexto-do-projeto.md
  core-update.md
  interface.md
  nota-rank-math.md
  suites-e-fluxos.md
  sxo-pos-clique.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.site` | https://exemplo.com |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `seo.console_de_busca` | ver `references/contexto-do-projeto.md` da skill |
| `seo.diagnostico_de_referencia` | ver `references/contexto-do-projeto.md` da skill |
| `seo.mapa_de_palavras` | ver `references/contexto-do-projeto.md` da skill |
| `seo.plugin` | ver `references/contexto-do-projeto.md` da skill |
| `seo.politica_crawlers_ia` | ver `references/contexto-do-projeto.md` da skill |
| `seo.llms_txt` | ver `references/contexto-do-projeto.md` da skill |
| `seo.suites` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-seo-e-geo
cd skill-seo-e-geo
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `seo-e-geo` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
