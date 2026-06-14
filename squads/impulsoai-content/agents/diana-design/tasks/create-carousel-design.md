---
task: "Create Carousel Design"
order: 1
input: |
  - instagram_carousel: Carrossel aprovado em instagram-carousel.md
  - company_context: Identidade da ImpulsoIA em company.md
output: |
  - carousel_design: Slides visuais criados no Canva em output/carousel-design/
---

# Create Carousel Design

Cria os slides visuais do carrossel no Canva usando o MCP do Canva, aplicando a identidade visual da ImpulsoIA com hierarquia clara, contraste adequado e consistência entre slides.

## Processo

1. Leia `squads/impulsoai-content/output/instagram-carousel.md` para obter o conteúdo de cada slide (headline, texto de suporte, accent keywords, background).
2. Leia `_opensquad/_memory/company.md` para absorver o contexto e identidade da ImpulsoIA.
3. **Defina o sistema de design** antes de criar qualquer slide:
   - Paleta: máx 5 cores (primary, secondary, accent, background, text) com hex codes
   - Tipografia: 1 fonte display (headlines) + 1 fonte body (texto de suporte), ambas do Google Fonts
   - Grid: margens, espaçamento, área segura
4. Apresente o sistema de design ao usuário e aguarde confirmação.
5. Crie os slides no Canva usando as ferramentas MCP disponíveis (mcp__claude_ai_Canva__*).
6. Exporte os designs ou forneça os links para revisão.

## Regras de design

- **Dimensões obrigatórias**: 1080x1440px (3:4 portrait para Instagram carousel)
- **Headline mínimo**: 43px, font-weight 600+
- **Texto de suporte mínimo**: 34px, font-weight 500+
- **Contraste**: toda combinação texto/fundo deve passar WCAG AA (4.5:1)
- **Sem contador de slides**: nunca "1/8" ou similar
- **Backgrounds alternados**: light → dark → accent → repete
- **Accent keywords** em cor de acento conforme indicado no carrossel

## Uso do Canva MCP

Utilize as ferramentas MCP do Canva disponíveis:
- `mcp__claude_ai_Canva__search-brand-templates` — buscar templates da marca
- `mcp__claude_ai_Canva__generate-design` — gerar novo design
- `mcp__claude_ai_Canva__perform-editing-operations` — editar elementos
- `mcp__claude_ai_Canva__export-design` — exportar o design final

## Formato de saída

Salve em `squads/impulsoai-content/output/carousel-design/`:
- Links dos designs no Canva para cada slide
- Um arquivo `design-system.md` com a paleta e tipografia usadas
