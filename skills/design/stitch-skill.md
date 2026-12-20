# stitch-skill (`stitch-design-taste`)

## O que faz
Variante clássica e opt-in criada para trabalhar com o **Google Stitch** (`labs.google/stitch`). Traduz as regras de direção de arte e anti-padrões do `taste-skill` em um arquivo `DESIGN.md` semântico, com descrições visuais claras e especificações exatas para o agente do Stitch gerar telas consistentes.

O que o `DESIGN.md` gerado define:
- Atmosfera visual (densidade, variância e nível de movimento).
- Paleta calibrada (máximo 1 cor de destaque, proibição de roxo/azul neon genérico de IA e de `#000000` puro).
- Arquitetura tipográfica (proibição de `Inter` e fontes genéricas; regras para dashboards e editorial).
- Hero section, comportamento de componentes (botões, cards, inputs, estados de loading/empty/error), grid responsivo e filosofia de movimento.

## Origem no GitHub
- Repositório atual: `https://github.com/Leonxlnx/taste-skill-classics` (movida de `Leonxlnx/taste-skill` a partir da v2.1.1)
- Nome técnico da skill: `stitch-design-taste`
- Caminho no repositório: `skills/stitch-skill/SKILL.md`

## Como instalar em um projeto

```bash
npx -y skills add Leonxlnx/taste-skill-classics --skill stitch-design-taste -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- Skill opt-in (`disable-model-invocation: true`): chame explicitamente pelo nome (`/stitch-design-taste` no Claude Code ou instruindo o Antigravity a seguir `.agents/skills/stitch-design-taste/SKILL.md`).
- Funciona em conjunto com o Google Stitch (web ou via Stitch MCP Server).
