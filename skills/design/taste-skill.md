# taste-skill (`design-taste-frontend`)

## O que faz
Skill principal de estilo e direção de arte anti-visual "com cara de IA" (`tasteskill 2.5.1`). Guia o agente para construir sites e interfaces profissionais (com referência visual em `figma.com` e `x.ai`) evitando layouts genéricos, textos clichês e excesso de cards repetitivos.

Principais capacidades:
- Classifica o projeto por tipo (`software`, `gaming`, `tech`, `product`, `service`, `place`) e adapta paleta, tipografia, composição e uso de efeitos.
- Garante uma seção por tela no desktop (`1440x900`), margens laterais alinhadas, entrada de hero (`data-enter`) e micro-interações discretas.
- Usa fotografias reais/licenciadas e UI real de produto (com shaders/WebGL restritos a `tech`, `gaming` e `software`).
- Inclui scripts locais em Node (`scripts/start.mjs`, `scripts/consistency.mjs`, `scripts/gate.mjs`, `scripts/photos.mjs`, `scripts/icons.mjs`, `scripts/perf.mjs`, `scripts/shoot.mjs`) para sortear tokens, validar layout em Chrome headless (`1440`, `1024`, `768`, `390`) e rodar um finish gate (`GATE: PASS` / `FAIL`).
- Já incorpora o fluxo de redesign de projetos existentes (`redesign-skill`), auditando a página atual em navegador real antes de alterar o design.

## Origem no GitHub
- Repositório: `https://github.com/Leonxlnx/taste-skill`
- Nome técnico da skill: `design-taste-frontend`
- Caminho no repositório: `skills/taste-skill/SKILL.md`

## Como instalar em um projeto

```bash
npx -y skills add Leonxlnx/taste-skill --skill design-taste-frontend -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- **Antigravity:** lida automaticamente a partir de `.agents/skills/design-taste-frontend/SKILL.md` ao criar, redesenhar ou revisar landing pages, sites institucionais, SaaS ou apps web.
- **Claude Code:** usa o symlink `.claude/skills/design-taste-frontend` (e possui Stop hook configurado no frontmatter para rodar `scripts/gate.mjs` quando um build de taste-skill está armado).
- **Requisitos:** Node 22+ e Chrome, Edge ou Chromium instalados na máquina (`ffmpeg` opcional para WebP/recorte de imagens).
