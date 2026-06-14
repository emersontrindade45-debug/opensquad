---
task: "Create YouTube Shorts Script"
order: 1
input: |
  - selected_angle: Ângulo aprovado em selected-angle.md
output: |
  - shorts_script: Script completo de 60s com indicações de edição em youtube-shorts-script.md
---

# Create YouTube Shorts Script

Escreve o script completo de YouTube Shorts com 130-150 palavras, dividido em GANCHO (0-3s), DESENVOLVIMENTO (3-50s) e CTA (50-60s), com indicações de edição entre colchetes.

## Processo

1. Leia o ângulo em `squads/impulsoai-content/output/selected-angle.md`.
2. Escreva o GANCHO: 1-2 frases que criam tensão, curiosidade ou promessa imediata nos primeiros 3 segundos. Sem apresentação, sem "olá, eu sou".
3. Escreva o DESENVOLVIMENTO: entrega o valor prometido no gancho em linguagem oral, frases curtas, ritmo de fala natural.
4. Escreva o CTA: pede ação específica com razão concreta nos últimos 10 segundos.
5. Adicione indicações de edição [entre colchetes] onde relevante.
6. Conte as palavras: deve estar entre 130-150.

## Regras de escrita

- **Linguagem oral** — frases curtas, sem conectivos formais, sem jargão
- **Sem apresentação no gancho** — o nome da ImpulsoIA pode aparecer no desenvolvimento ou CTA
- **Indicações de edição** — [texto na tela: "X"], [corte rápido], [zoom], [B-roll: descrição]
- **130-150 palavras** — conta antes de entregar; ajusta se necessário

## Formato de saída (salvar em youtube-shorts-script.md)

```markdown
# Script YouTube Shorts — [Título/Tema]

**Ângulo:** [nome do ângulo]
**Contagem de palavras:** [N] palavras (~[N/2.5]s de fala)

---

## GANCHO (0-3s)

[Frase 1 — cria tensão ou promessa imediata]
[Frase 2 — opcional, amplia o gancho]
[texto na tela: "[PALAVRA-CHAVE EM CAPS]"]

---

## DESENVOLVIMENTO (3-50s)

[Frase 1]
[texto na tela: "[ponto importante]"]

[Frase 2-3]
[corte rápido]

[Frase 4-5]
[texto na tela: "[dado ou insight]"]

[Frase 6-7 — entrega o valor central]

---

## CTA (50-60s)

[Pedido de ação específico com razão concreta]
[texto na tela: "[CTA visual]"]
```
