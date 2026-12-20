# soft-skill (`high-end-visual-design`)

## O que faz
Variante clássica e opt-in do `taste-skill` focada em estética calma, polida, com contraste suave, bastante espaço em branco (`macro-whitespace`) e animações com física de mola (`spring motion`).

Principais diretrizes:
- Trabalha com três arquétipos de textura/vibe (`Ethereal Glass`, `Editorial Luxury`, `Soft Structuralism`) e layouts assimétricos (`Asymmetrical Bento`, `Z-Axis Cascade`, `Editorial Split`) com colapso responsivo abaixo de `768px`.
- Aplica arquitetura de containers aninhados ("Double-Bezel"), botões em pílula com ícone circular interno ("Button-in-Button"), curvas `cubic-bezier` suaves e revelação progressiva via `IntersectionObserver` / Framer Motion.
- Impõe guardrails de performance (animar apenas `transform` e `opacity`, evitar `backdrop-blur` em containers roláveis e evitar `h-screen` no mobile em favor de `min-h-[100dvh]`).

## Origem no GitHub
- Repositório atual: `https://github.com/Leonxlnx/taste-skill-classics` (movida de `Leonxlnx/taste-skill` a partir da v2.1.1)
- Nome técnico da skill: `high-end-visual-design`
- Caminho no repositório: `skills/soft-skill/SKILL.md`

## Como instalar em um projeto

```bash
npx -y skills add Leonxlnx/taste-skill-classics --skill high-end-visual-design -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- Por possuir `disable-model-invocation: true`, **não é ativada automaticamente**: deve ser chamada explicitamente pelo usuário ou citada no prompt (ex.: `/high-end-visual-design` no Claude Code ou pedindo para ler `.agents/skills/high-end-visual-design/SKILL.md` no Antigravity).
