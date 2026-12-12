# awesome-design-md

## O que faz
Biblioteca com **134 arquivos `DESIGN.md`** inspirados em design systems reais de empresas e produtos conhecidos (como Apple, Linear, SpaceX, Tesla, Stripe, Vercel, Anthropic, Coinbase, Notion, Supabase, etc.).

Cada `design-md/<marca>/DESIGN.md` documenta em Markdown puro:
- Paleta de cores, papéis semânticos e superfícies (light/dark).
- Tipografia, escalas, pesos e hierarquia.
- Espaçamentos, grid, raios de borda, sombras e estados de componentes.

## Origem no GitHub
- Repositório oficial: `https://github.com/VoltAgent/awesome-design-md`
- Observação técnica: o repositório oficial da VoltAgent contém a coleção `design-md/<marca>/DESIGN.md`, mas não traz um arquivo `SKILL.md` na raiz (portanto `npx skills add VoltAgent/awesome-design-md` retorna `No valid skills found`).

## Como instalar em um projeto
Para usar como skill no Antigravity e no Claude Code mantendo a fonte oficial da VoltAgent:

```bash
git clone --depth 1 https://github.com/VoltAgent/awesome-design-md.git /tmp/awesome-design-md-tmp
mkdir -p .agents/skills/awesome-design-md
cp -r /tmp/awesome-design-md-tmp/design-md /tmp/awesome-design-md-tmp/README.md /tmp/awesome-design-md-tmp/LICENSE .agents/skills/awesome-design-md/
ls -1 .agents/skills/awesome-design-md/design-md | sort > .agents/skills/awesome-design-md/STYLE_INDEX.txt
rm -rf /tmp/awesome-design-md-tmp
```

Depois, garanta um `SKILL.md` em `.agents/skills/awesome-design-md/SKILL.md` instruindo o agente a consultar `STYLE_INDEX.txt` e ler apenas o `design-md/<marca>/DESIGN.md` escolhido, e crie o symlink para o Claude Code:

```bash
mkdir -p .claude/skills
ln -sfn ../../.agents/skills/awesome-design-md .claude/skills/awesome-design-md
```

## Como integrar com Claude Code ou Antigravity
- Peça ao agente para aplicar o estilo de uma marca específica (ex.: *"use o DESIGN.md da Linear"* ou *"adapte essa tela usando o design system da Apple"*).
- O agente lê apenas o `DESIGN.md` da marca escolhida para não poluir o contexto.
