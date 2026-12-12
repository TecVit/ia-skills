# web-design-guidelines

## O que faz
Skill oficial da Vercel Labs para auditoria e revisão de código de interface contra as **Web Interface Guidelines** (mais de 100 regras de acessibilidade, foco, contraste, HTML semântico, navegação por teclado, formulários, performance e UX).

Fluxo de funcionamento:
1. Lê o conjunto de regras empacotado localmente em `references/command.md` dentro da pasta da skill (sem depender de busca na rede).
2. Lê os arquivos ou padrões de arquivos solicitados pelo usuário.
3. Verifica o código contra todas as regras das diretrizes.
4. Reporta os achados de forma objetiva no formato `arquivo:linha`.

## Origem no GitHub
- Repositório: `https://github.com/vercel-labs/agent-skills`
- Nome técnico da skill: `web-design-guidelines`
- Caminho no repositório: `skills/web-design-guidelines/SKILL.md`
- Fonte das regras: `vercel-labs/web-interface-guidelines`

## Como instalar em um projeto

```bash
npx -y skills add vercel-labs/agent-skills --skill web-design-guidelines -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- Ativada automaticamente ou sob demanda quando você pedir para revisar UI, checar acessibilidade, auditar design, revisar UX ou validar o site contra boas práticas (ex.: `/web-design-guidelines src/components/`).
