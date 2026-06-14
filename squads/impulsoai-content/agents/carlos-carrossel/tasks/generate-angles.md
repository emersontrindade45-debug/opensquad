---
task: "Generate Angles"
order: 1
input: |
  - selected_news: Notícia escolhida pelo usuário em selected-news.md
output: |
  - angles: 5 ângulos emocionais distintos em angles.md
---

# Generate Angles

Gera 5 ângulos emocionais distintos a partir da notícia selecionada. Cada ângulo é uma perspectiva emocional diferente para contar a mesma história — não são notícias diferentes, são lentes diferentes sobre a mesma notícia.

## O que é um ângulo

Um ângulo é a perspectiva emocional usada para enquadrar a notícia. A mesma notícia "Canva lança ferramenta de IA para criar posts automaticamente" gera ângulos completamente diferentes:

- **Medo**: "Em 6 meses, agências sem IA vão perder clientes para o Canva"
- **Oportunidade**: "Essa janela de 90 dias é a sua vantagem antes que todo mundo descubra"
- **Educacional**: "Testei a nova IA do Canva — o que funciona e o que ainda é limitado"
- **Contrário**: "O hype da IA no design — o que ninguém te conta sobre as limitações"
- **Inspiracional**: "Imagine criar 30 posts em 1 hora. Isso já é realidade para PMEs"

## Processo

1. Leia a notícia selecionada em `squads/impulsoai-content/output/selected-news.md`.
2. Identifique o fato central (o que aconteceu) e o impacto para empreendedores/PMEs.
3. Gere 5 ângulos usando drivers emocionais distintos: Medo, Oportunidade, Educacional, Contrário, Inspiracional.
4. Para cada ângulo, escreva: nome do driver + título de carrossel de exemplo (máx 15 palavras) + uma frase explicando o que o conteúdo abordaria.

## Formato de saída (salvar em angles.md)

```markdown
# Ângulos — [Título da notícia]

## Ângulo 1 — Medo
**Título sugerido:** [título do carrossel, máx 15 palavras]
**O que aborda:** [uma frase explicando a abordagem]

## Ângulo 2 — Oportunidade
**Título sugerido:** [título do carrossel]
**O que aborda:** [uma frase]

## Ângulo 3 — Educacional
**Título sugerido:** [título do carrossel]
**O que aborda:** [uma frase]

## Ângulo 4 — Contrário
**Título sugerido:** [título do carrossel]
**O que aborda:** [uma frase]

## Ângulo 5 — Inspiracional
**Título sugerido:** [título do carrossel]
**O que aborda:** [uma frase]
```
