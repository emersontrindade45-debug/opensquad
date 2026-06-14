---
task: "Review All Content"
order: 1
input: |
  - instagram_carousel: instagram-carousel.md
  - linkedin_post: linkedin-post.md
  - youtube_shorts: youtube-shorts-script.md
  - quality_criteria: pipeline/data/quality-criteria.md
  - anti_patterns: pipeline/data/anti-patterns.md
output: |
  - review_report: Relatório com veredicto, scores e feedback em review-report.md
---

# Review All Content

Revisa os três formatos de conteúdo (Instagram, LinkedIn, YouTube Shorts) contra os critérios de qualidade definidos e emite veredicto estruturado para cada um.

## Processo

1. Leia `squads/impulsoai-content/pipeline/data/quality-criteria.md` e `squads/impulsoai-content/pipeline/data/anti-patterns.md`.
2. Leia os três outputs: `instagram-carousel.md`, `linkedin-post.md`, `youtube-shorts-script.md`.
3. Para cada formato, avalie cada critério com score 1-10 e justificativa quando abaixo de 8.
4. Aplique o gatilho de reprovação automática: qualquer critério abaixo de 4/10 = REJECT imediato.
5. Calcule média e emita veredicto: APPROVE (≥7 e nenhum <4) / CONDITIONAL APPROVE (≥7 mas há critérios entre 4-6) / REJECT (<7 ou algum <4).
6. Liste mudanças obrigatórias (se REJECT ou CONDITIONAL) com localização exata e como corrigir.
7. Liste sugestões não-bloqueantes separadamente.

## Critérios por formato

**Instagram Carousel:**
- Hook do slide 1 para o scroll (max 20 palavras)
- 40-80 palavras por slide
- Hierarquia visual em dois níveis
- Caption com hook nos primeiros 125 caracteres
- CTA específico no último slide e na caption
- Tom da ImpulsoIA: descontraído e prático

**LinkedIn Post:**
- Hook nos primeiros 210 caracteres
- Primeira pessoa ao longo de todo o post
- Parágrafos de 1-3 linhas
- Sem URL no corpo
- Pergunta genuína no final
- 3-5 hashtags no final

**YouTube Shorts:**
- Gancho nos primeiros 3 segundos (1-2 frases sem apresentação)
- 130-150 palavras totais
- Indicações de edição presentes
- CTA específico com razão concreta nos últimos 10s
- Linguagem oral, sem conectivos formais

## Formato de saída (salvar em review-report.md)

```markdown
# Relatório de Revisão — [Data]

---

## Instagram Carousel

**Veredicto: APPROVE / CONDITIONAL APPROVE / REJECT**

| Critério | Score | Justificativa |
|----------|-------|---------------|
| Hook slide 1 | X/10 | ... |
| Palavras por slide | X/10 | ... |
| Hierarquia visual | X/10 | ... |
| Caption hook 125chars | X/10 | ... |
| CTA específico | X/10 | ... |
| Tom ImpulsoIA | X/10 | ... |
| **Média** | **X/10** | |

[Mudanças obrigatórias — se REJECT ou CONDITIONAL:]
1. [O que mudar] em [localização exata]: [como corrigir]

[Sugestões não-bloqueantes:]
- [sugestão]

---

## LinkedIn Post

**Veredicto: APPROVE / CONDITIONAL APPROVE / REJECT**

[mesma estrutura]

---

## YouTube Shorts

**Veredicto: APPROVE / CONDITIONAL APPROVE / REJECT**

[mesma estrutura]

---

## Veredicto Geral

[APPROVE ALL / X formato(s) precisam de ajuste]
```
