# playwright-cli

## O que faz
Skill oficial da Microsoft para automação de navegador via terminal usando o pacote **`@playwright/cli`**. Permite que agentes de código abram páginas, naveguem, preencham formulários, cliquem em elementos, inspecionem o DOM/texto via snapshots e tirem screenshots sem sobrecarregar a janela de contexto como servidores MCP pesados.

Principais comandos suportados pela skill:
- Sessão e navegação: `playwright-cli open <url>`, `goto <url>`, `go-back`, `reload`, `resize <w> <h>`, `close`.
- Interação por referência de snapshot (`e3`, `e15`, etc.): `snapshot`, `click`, `dblclick`, `fill`, `type`, `select`, `check`, `hover`, `press`.
- Inspeção e captura: `find`, `eval`, `screenshot`.

## Origem no GitHub / npm
- Repositório: `https://github.com/microsoft/playwright-cli`
- Pacote npm: `@playwright/cli`
- Nome técnico da skill: `playwright-cli`
- Caminho no repositório: `skills/playwright-cli/SKILL.md`

## Como instalar em um projeto

1. Instalar a CLI globalmente (se ainda não estiver instalada na máquina):

```bash
npm install -g @playwright/cli@latest
```

2. Instalar a skill no projeto para Antigravity e Claude Code:

```bash
npx -y skills add https://github.com/microsoft/playwright-cli --skill playwright-cli -a antigravity -a claude-code -y
```

*(Alternativamente, o próprio binário possui `playwright-cli install --skills=agents` e `playwright-cli install --skills=claude`.)*

## Como integrar com Claude Code ou Antigravity
- A skill declara `allowed-tools: Bash(playwright-cli:*) Bash(npx playwright:*) Bash(npx --no-install playwright:*)`.
- Basta pedir ao agente para abrir o app local (ex.: `http://localhost:3000`), testar fluxos de UI, verificar responsividade ou tirar screenshots para validar mudanças de frontend.
