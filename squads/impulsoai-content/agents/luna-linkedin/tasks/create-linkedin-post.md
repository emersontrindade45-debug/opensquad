---
task: "Create LinkedIn Post"
order: 1
input: |
  - selected_angle: Ângulo aprovado em selected-angle.md
  - instagram_carousel: Carrossel criado em instagram-carousel.md (para consistência de mensagem)
output: |
  - linkedin_post: Post LinkedIn completo em linkedin-post.md
---

# Create LinkedIn Post

Escreve o post LinkedIn completo em primeira pessoa, com hook antes do "ver mais", insights práticos e pergunta genuína no final. Não é uma cópia do carrossel — é a mesma história recontada para o formato e audiência do LinkedIn.

## Processo

1. Leia o ângulo em `squads/impulsoai-content/output/selected-angle.md`.
2. Leia o carrossel em `squads/impulsoai-content/output/instagram-carousel.md` para manter consistência de mensagem.
3. Escreva o hook: 2 linhas, máx 210 caracteres, que funcionam antes do "ver mais".
4. Escreva o corpo em primeira pessoa: contexto + 3-5 insights em lista ou parágrafos curtos.
5. Adicione takeaway de uma linha e pergunta genuína.
6. Adicione 3-5 hashtags no final (fora do corpo).

## Regras de escrita

- **Primeira pessoa obrigatória**: "eu aprendi", "percebi", "na minha visão"
- **Parágrafos de 1-3 linhas** — linha em branco entre cada um
- **Nenhuma URL no corpo** — se precisar referenciar, diga "link nos comentários"
- **Pergunta genuína** — algo que o leitor consegue responder com sua experiência real
- **3-5 hashtags** no final, na última linha, fora do corpo

## Formato de saída (salvar em linkedin-post.md)

```markdown
# Post LinkedIn — [Título/Tema]

**Ângulo:** [nome do ângulo]

---

## Hook
[Primeiros 210 caracteres — funciona antes do "ver mais"]

---

## Corpo

[Parágrafo de contexto — 2-3 linhas]

[Transição para insights]

**O que aprendi:**

- [Insight 1 — específico e acionável]
- [Insight 2]
- [Insight 3]
- [Insight 4 — opcional]
- [Insight 5 — opcional]

[Takeaway de uma linha]

---

## CTA / Pergunta

[Pergunta genuína que o leitor consegue responder com a própria experiência]

---

## Hashtags

#hashtag1 #hashtag2 #hashtag3
```
