# impeccable (`impeccable`)

## O que faz
Critica, refina e documenta qualquer interface (site, dashboard, app, login), tirando o visual genérico "com cara de IA". Complementa a `design-taste-frontend`, que é focada em landing pages e sites e não mexe no `DESIGN.md`.

Comandos principais:
- `init`: registra produto e público no `PRODUCT.md`.
- `document`: gera ou atualiza o `DESIGN.md` a partir do código.
- `critique`: revisão de UX e visual com nota.
- `polish`: acabamento final antes da entrega.

## Origem no GitHub
- Repositório: `https://github.com/pbakaus/impeccable`
- Nome técnico da skill: `impeccable`

## Como instalar em um projeto

```bash
npx -y skills add pbakaus/impeccable --skill impeccable -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- **Antigravity:** lida a partir de `.agents/skills/impeccable/SKILL.md`. Peça "use a impeccable critique nesta tela".
- **Observação:** no primeiro uso, baixa um executável do GitHub do projeto e confere o checksum.
