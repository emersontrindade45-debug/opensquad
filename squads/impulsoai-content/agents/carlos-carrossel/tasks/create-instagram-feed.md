---
task: "Create Instagram Feed Carousel"
order: 2
input: |
  - selected_angle: Ângulo aprovado pelo usuário em selected-angle.md
  - tone_of_voice: Tom selecionado pelo usuário de tone-of-voice.md
output: |
  - instagram_carousel: Carrossel completo (8-10 slides + caption + hashtags) em instagram-carousel.md
---

# Create Instagram Feed Carousel

Escreve o carrossel completo para Instagram com 8-10 slides, caption persuasivo e hashtags. Antes de escrever, apresenta o tom de voz para o usuário escolher.

## Processo

1. Leia o ângulo aprovado em `squads/impulsoai-content/output/selected-angle.md`.
2. Leia `squads/impulsoai-content/pipeline/data/tone-of-voice.md` e apresente as opções ao usuário. Aguarde escolha antes de continuar.
3. Escolha o formato de carrossel mais adequado ao ângulo (Editorial, Listicle, Tutorial, Mito vs Realidade, Antes e Depois, Storytelling, ou Problema→Solução) e justifique em uma linha.
4. Escreva 8-10 slides seguindo a estrutura do formato escolhido.
5. Escreva a caption com hook nos primeiros 125 caracteres.
6. Adicione 5-15 hashtags (mix niche + broad).

## Regras de escrita

- Slide 1 (Cover): título máx 20 palavras que para o scroll
- Cada slide: headline bold + texto de suporte = 40-80 palavras total
- Indicar accent keywords (palavras para destacar em cor de acento)
- Indicar background de cada slide (light / dark / accent)
- Sem contador de slides (sem "1/8" ou similar)
- Tom da ImpulsoIA: descontraído, prático, próximo — conversa, não palestra
- Caption: hook nos primeiros 125 caracteres + pergunta aberta ou CTA específico no final

## Formato de saída (salvar em instagram-carousel.md)

```markdown
# Carrossel Instagram — [Título]

**Formato:** [nome do formato escolhido] — [justificativa em uma linha]
**Tom:** [tom escolhido pelo usuário]
**Ângulo:** [nome do ângulo]

---

## Slides

### Slide 1 (Cover)
**Título:** [máx 20 palavras]
**Background:** cover photo / [cor]
**Accent keywords:** [palavras para destacar]

### Slide 2 ([Papel no formato])
**Headline:** [texto bold grande]
**Texto de suporte:** [texto menor]
**Background:** light / dark / accent
**Accent keywords:** [palavras para destacar]

[...continua até slide 8-10...]

### Slide N (CTA)
**CTA:** [ação específica — não genérica]
**Background:** [cor]

---

## Caption

[Hook — primeiros 125 caracteres que compelem o "mais"]

[Corpo — 2-3 parágrafos curtos com line breaks]

[Pergunta ou CTA final]

---

## Hashtags

#hashtag1 #hashtag2 #hashtag3 [5-15 no total]
```
