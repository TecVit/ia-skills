# Catálogo de Skills para IAs (Claude Code & Antigravity)

Pasta de referência com a documentação e comandos de instalação das skills usadas nos projetos.
Qualquer agente (Claude Code ou Antigravity) pode ler estes arquivos para entender o que cada skill faz e integrá-la em um novo projeto.

## Convenção de diretórios nos projetos

- **Antigravity (`agy`):** `.agents/skills/<skill-name>/SKILL.md`
- **Claude Code (`claude`):** `.claude/skills/<skill-name>/SKILL.md` (normalmente symlink para `../../.agents/skills/<skill-name>`)

Comando padrão para instalar via `skills` CLI para ambos os agentes no projeto atual:

```bash
npx -y skills add <owner/repo> --skill <skill-name> -a antigravity -a claude-code -y
```

## Índice de Skills

| Arquivo | Nome técnico | Repositório GitHub | Função resumida |
| --- | --- | --- | --- |
| [`taste-skill.md`](./taste-skill.md) | `design-taste-frontend` | `Leonxlnx/taste-skill` | Direção de arte anti-visual "com cara de IA", sistema visual, verificação em navegador |
| [`soft-skill.md`](./soft-skill.md) | `high-end-visual-design` | `Leonxlnx/taste-skill-classics` | Estilo clássico suave, alto contraste refinado, muito whitespace e spring motion |
| [`stitch-skill.md`](./stitch-skill.md) | `stitch-design-taste` | `Leonxlnx/taste-skill-classics` | Geração de `DESIGN.md` semântico otimizado para Google Stitch |
| [`redesign-skill.md`](./redesign-skill.md) | `redesign-existing-projects` (integrada) | `Leonxlnx/taste-skill` | Auditoria e redesign de sites/telas existentes (incorporada em `design-taste-frontend`) |
| [`web-design-guidelines.md`](./web-design-guidelines.md) | `web-design-guidelines` | `vercel-labs/agent-skills` | Auditoria de UI: acessibilidade, foco, contraste, semântica e UX |
| [`awesome-design-md.md`](./awesome-design-md.md) | `awesome-design-md` | `VoltAgent/awesome-design-md` | Biblioteca de 134 `DESIGN.md` reais (Apple, Linear, SpaceX, Tesla, Stripe, etc.) |
| [`image-to-code.md`](./image-to-code.md) | `image-to-code` | `Leonxlnx/imagegen-skills` | Workflow image-first: gera/analisa referências visuais e implementa o frontend fiel |
| [`playwright-cli.md`](./playwright-cli.md) | `playwright-cli` | `microsoft/playwright-cli` | Automação de navegador via CLI (`@playwright/cli`) para testes, snapshots e prints |
