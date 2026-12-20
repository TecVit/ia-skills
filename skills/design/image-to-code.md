# image-to-code

## O que faz
Skill de workflow **image-first** para transformar referências visuais em código frontend fiel. Para tarefas visuais importantes, obriga o agente a seguir a sequência:
1. **Gerar ou obter imagens de referência por seção** (uma imagem legível por seção, evitando quadros minúsculos e comprimidos ou recortes improvisados).
2. **Analisar profundamente** cada imagem (hierarquia tipográfica, paleta, espaçamento, composição, estrutura de componentes).
3. **Implementar o código** reproduzindo fielmente a referência, evitando "cards dentro de cards" e mantendo o hero limpo, espaçoso e visível em tela de laptop.

## Origem no GitHub
- Repositório atual: `https://github.com/Leonxlnx/imagegen-skills` (movida do pacote `Leonxlnx/taste-skill` a partir da v2.1.1)
- Nome técnico da skill: `image-to-code`
- Caminho no repositório: `skills/image-to-code/SKILL.md`

## Como instalar em um projeto

```bash
npx -y skills add Leonxlnx/imagegen-skills --skill image-to-code -a antigravity -a claude-code -y
```

## Como integrar com Claude Code ou Antigravity
- Útil quando você fornece prints/mockups de referência ou pede para o agente primeiro gerar referências visuais (ex.: via subagente `image-generator` no Antigravity) antes de codificar a interface.
- Funciona bem em conjunto com `design-taste-frontend` e `playwright-cli` para validar o resultado final no navegador.
