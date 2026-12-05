# Interface — seo-e-geo

**Quando entra:** Visibilidade em busca nas cinco camadas — SEO (ranking), AEO (resposta direta, snippet, PAA, voz), GEO (citado por ChatGPT, Perplexity, Gemini, AI Overviews), AIO (marca como entidade) e SXO (pós-clique que converte): diz qual camada está quebrada e qual suíte ou skill resolve cada item. Use para "SEO", "AEO", "GEO", "AIO", "SXO", "keyword", "meta description", "linkagem interna", "featured snippet", "schema", "llms.txt", "robots.txt", "Search Console", "canibalização", "nota Rank Math", "aparecer no ChatGPT", "citabilidade", "entidade", "auditoria SEO", "sitemap", "redirect". NÃO use para escrever o conteúdo (`redacao-editorial`) nem gravar meta ou schema no CMS (`site-wordpress`).

**Recebe:** URL ou conteúdo, objetivo, busca e dados disponíveis

**Entrega:** diagnóstico por camada e plano de execução com evidência

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se a decisão depender de medida ou comparação → dados-e-metricas** (`propria:dados-e-metricas`). Entregue: diagnóstico por camada e plano de execução com evidência; decisões, fontes, restrições e pendências preservadas. Localização: `../dados-e-metricas/SKILL.md`.
- **Se houver conteúdo editorial de site a produzir → redacao-editorial** (`propria:redacao-editorial`). Entregue: diagnóstico por camada e plano de execução com evidência; decisões, fontes, restrições e pendências preservadas. Localização: `../redacao-editorial/SKILL.md`.
- **Se for necessário obter diagnóstico e correção de infraestrutura com evidência → infra-web** (`propria:infra-web`). Entregue: diagnóstico por camada e plano de execução com evidência; decisões, fontes, restrições e pendências preservadas. Localização: `../infra-web/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar problema técnico, editorial, autoridade e presença em IA; documentar evidência antes de recomendar mudança.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
