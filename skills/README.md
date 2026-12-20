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

## Pastas

| Pasta | Para quê |
| --- | --- |
| [`design/`](./design/README.md) | Visual, bom gosto, imagem para código |
| [`animacao/`](./animacao/README.md) | Criar e revisar animações |
| [`humanizacao/`](./humanizacao/README.md) | Texto sem cara de IA |
| [`codigo/`](./codigo/README.md) | Planejar, testar, depurar, commitar |
| [`verificacao/`](./verificacao/README.md) | Conferir a tarefa, revisar, testar no navegador |
| [`ferramentas/`](./ferramentas/README.md) | Achar novas skills |

## Para o agente

Se pedirem para instalar as skills deste catálogo, leia o `README.md` de cada pasta pedida e rode os comandos de "Instalar" na raiz do projeto de destino.
