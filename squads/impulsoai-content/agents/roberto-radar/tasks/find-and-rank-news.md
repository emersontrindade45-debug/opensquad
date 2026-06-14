---
task: "Find and Rank News"
order: 1
input: |
  - research_focus: Tema e período definidos pelo usuário em research-focus.md
output: |
  - news_briefing: Briefing rankeado com 3-7 notícias em news-briefing.md
---

# Find and Rank News

Busca notícias recentes de IA e tech nas fontes aprovadas e entrega um briefing rankeado com potencial de engajamento para o público de empreendedores e PMEs da ImpulsoIA.

## Fontes aprovadas (buscar nesta ordem)

1. https://www.indiehackers.com — comunidade de fundadores e indie hackers
2. https://news.ycombinator.com/ — Hacker News, tendências de tech e startups
3. https://community.openai.com/ — comunidade OpenAI, novidades de IA
4. https://www.producthunt.com/ — lançamentos de produtos e ferramentas
5. https://www.reddit.com/ — subreddits relevantes: r/artificial, r/entrepreneur, r/startups, r/SaaS

## Processo

1. Leia `squads/impulsoai-content/output/research-focus.md` para obter o tema e o período.
2. Use `web_search` com queries como: `"{tema}" site:news.ycombinator.com`, `"{tema}" site:indiehackers.com`, `"{tema}" IA empreendedor`, `"{tema}" pequenas empresas inteligência artificial`.
3. Para cada fonte, colete os 2-3 resultados mais relevantes do período solicitado.
4. Filtre pelo critério: "Um dono de pequena empresa se importaria com isso?"
5. Score cada notícia de 1-5 com base em: relevância para PMEs (0-2pts) + frescor (0-2pts) + potencial de engajamento (0-1pt).
6. Selecione as 5 melhores (mínimo 3, máximo 7) e monte o briefing.

## Formato de saída (salvar em news-briefing.md)

```markdown
# Briefing de Notícias — [Data] — Tema: [tema]

## Notícia 1 — Score: X/5 ⭐
**Título:** [título original]
**Fonte:** [nome da fonte]
**URL:** [link]
**Data:** [data de publicação]
**Resumo:** [2 frases explicando o que aconteceu e por que importa para PMEs]
**Potencial:** [por que essa notícia vai engajar empreendedores]

## Notícia 2 — Score: X/5
...

## Notícia N — Score: X/5
...
```
