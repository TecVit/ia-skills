# redesign-skill (`redesign-existing-projects`)

## O que faz
Era a skill dedicada a auditar, reestilizar e redesenhar páginas ou telas de aplicações já existentes sem quebrar funcionalidades nem perder conteúdo.

## Status atual (v2.1.1+ / v2.5.1)
- **Incorporada na skill principal `design-taste-frontend` (`taste-skill`).**
- Na tag `v2.1.2` de `Leonxlnx/taste-skill`, o arquivo `skills/redesign-skill/SKILL.md` passou a ser apenas um aviso de aposentadoria (`Retired: redesigns, restyles and design reviews are part of design-taste-frontend`) apontando para a rota "Redesign or review" dentro de `design-taste-frontend`.
- O fluxo atual audita a página existente em um navegador real antes de editar qualquer código, preserva a stack e o comportamento funcionando, e valida o resultado com capturas antes/depois.

## Origem no GitHub
- Repositório atual: `https://github.com/Leonxlnx/taste-skill` (dentro de `skills/taste-skill/SKILL.md`)
- Histórico legado (stub da v2.1.2): `https://github.com/Leonxlnx/taste-skill/blob/v2.1.2/skills/redesign-skill/SKILL.md`

## Como instalar em um projeto
Basta instalar a `design-taste-frontend`:

```bash
npx -y skills add Leonxlnx/taste-skill --skill design-taste-frontend -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- Peça um redesign, restyle ou revisão visual de uma página existente e o agente ativará `design-taste-frontend` usando o fluxo de redesign integrado.
