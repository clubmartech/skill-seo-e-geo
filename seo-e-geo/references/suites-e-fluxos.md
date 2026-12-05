# Suítes de auditoria de SEO e GEO — o que pedir a cada uma

Roteamento para quem tem instalada uma suíte de auditoria (de SEO, de GEO ou as duas). Os nomes de comando mudam por
instalação: confira o que existe antes de prometer uma saída. Sem suíte, o método das outras referências cobre o raciocínio
e o console de busca cobre a medida. Parâmetros do projeto vêm do contexto (`marca.nome`, `marca.site`, `mercado.*`, `seo.*`).

## Que tipo de ferramenta para qual pergunta

| Pergunta | Use | Observação |
| --- | --- | --- |
| Auditoria técnica, página isolada, sitemap, schema, Core Web Vitals | suíte de SEO | confira como ela roda (scripts, dependências) antes de executar |
| Brief de conteúdo com palavras-chave e links internos | gerador de brief da suíte + mapa de palavras do projeto | o brief genérico não conhece o seu mapa: cruze à mão |
| Pontuação de GEO (citabilidade, crawlers de IA, `llms.txt`, menções de marca, comparação mensal) | suíte de GEO | a pontuação é hipótese, não resultado de citação (ver `camadas-de-visibilidade.md`) |
| Como escrever para ser citado (resposta, FAQ, entidades) | skill `ai-seo` + `redacao-editorial` | a suíte aponta o problema; a reescrita é trabalho editorial |
| Estratégia de conteúdo, clusters, o que escrever | `content-strategy`, `programmatic-seo` | cruze com o catálogo e com o console de busca |
| Schema.org de uma página | `schema` | validar antes de injetar; injetar é pergunta antes |
| Página de comparação ou alternativa | `competitors` | n/a |

**Quando mais de uma skill dispara** ("seo", "geo", "audit", "schema", "llms.txt" aparecem em várias):

| Pedido | Vai para |
| --- | --- |
| SEO técnico, sitemap, Core Web Vitals, hreflang, backlinks, clusters, brief | suíte de SEO |
| Pontuação de GEO, citabilidade, crawlers de IA, `llms.txt`, menções, comparação mensal | suíte de GEO |
| Reescrever para ser citado, FAQ, entidades, formato de resposta | `ai-seo` + `redacao-editorial` |
| Schema de uma página | suíte para gerar e validar; `schema` para explicar |
| Auditoria completa do site | SEO **e** GEO; um único relatório consolidado no idioma do projeto |

## Rodando a suíte de GEO no seu projeto

Muitas suítes de GEO nascem para agência (falam em cliente, prospecto, proposta). Aqui ela serve ao **diagnóstico do próprio
site**; fixe os parâmetros abaixo uma vez para não redescobrir tudo a cada rodada.

| Parâmetro | De onde vem |
| --- | --- |
| URL e padrões de página (`/blog/<slug>/`, `/produto/<slug>/`) | `marca.site` e o mapa do site |
| Nome da marca | `marca.nome` |
| Tipo de negócio | `mercado.segmento` (diga o que o negócio é e o que **não** é) |
| Locais | `mercado.paises` e se o negócio é local ou online |
| Plataforma | `canais.cms` e plugins relevantes |
| Idioma | a análise pode rodar em inglês se a suíte exigir; **o entregável sai no idioma do projeto** (`mercado.idioma`) |
| Concorrentes e referência de comparação | auditorias anteriores; escolha antes de rodar |

**Fluxos e destino de cada saída:**

- **Auditoria completa ou rápida:** rode de uma pasta de trabalho (muitas suítes gravam no diretório atual). O relatório consolidado,
  no idioma do projeto, vai para a pasta de relatórios (`operacao.repositorio_ativos`), com a data no nome. Guarde o relatório bruto ao
  lado, com a mesma data: ele é a linha de base da comparação do mês seguinte. Sem linha de base não há delta.
- **Citabilidade de uma página:** use antes de publicar ou ao decidir o que atualizar primeiro. As reescritas sugeridas passam por
  `redacao-editorial`; não cole o texto da suíte no site.
- **Crawlers de IA:** confira **onde o `robots.txt` é de fato editado** (arquivo, plugin ou painel). A cópia local é só referência.
  Não bloqueie crawler de IA sem decisão explícita (`seo.politica_crawlers_ia`).
- **`llms.txt`:** a fonte de verdade é a curadoria versionada (`seo.llms_txt`), de onde um script gera o mapa curado e o inventário.
  A saída da suíte vale como lista de sugestões para a curadoria, nunca como substituta; editar o arquivo gerado à mão é perder a
  edição na próxima geração.
- **Menções de marca:** olhe as plataformas que importam para o **seu mercado** (perfis profissionais, vídeo, podcast, veículos do setor).
  A pontuação genérica pesa enciclopédia e fórum; em muitos mercados e idiomas eles valem pouco. Leia a nota com esse desconto.
- **Relatório em PDF:** acrescente o tema de marca como **segundo** CSS do pandoc e passe os metadados do projeto:

```bash
pandoc RELATORIO.md --to html5 --standalone --embed-resources \
  --template <suite>/templates/<template>.html \
  --css <suite>/templates/<estilo-base>.css \
  --css "<caminho da skill>/assets/geo-report-tema.css" \
  --metadata title="Auditoria GEO — <marca.nome>" --metadata brand_name="<marca.nome>" \
  --metadata domain="<marca.site sem https://>" --metadata date="<data>" \
  --metadata business_type="<mercado.segmento>" --metadata locations="<mercado.paises>" \
  --metadata platform="<canais.cms>" -o RELATORIO.html
```

  Requer `pandoc` e um navegador em modo headless. O texto fixo da capa pode vir em inglês do template da suíte: se o PDF for para
  público externo, traduza antes. `assets/geo-brand.modelo.json` alimenta o auxiliar de marca da suíte (se existir); preencha a partir
  do `marca.json`.
- **Comparação mensal:** linha de base = o bruto datado da rodada anterior.
- **Funções comerciais de agência (prospecção, proposta):** não se aplicam à auditoria do próprio site.
- **Atualizar a suíte:** é mudança de dependência (pergunte antes); depois, registre a versão instalada.
