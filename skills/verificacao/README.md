# Verificação

| Skill | O que faz | Origem |
| --- | --- | --- |
| `verification-before-completion` | Obriga a rodar e conferir antes de dizer que terminou | `obra/superpowers` |
| `code-review` | Revisa as mudanças contra os padrões do repo e contra o pedido | `mattpocock/skills` |
| `security-review` | Procura vulnerabilidades no código | `getsentry/skills` |
| [`playwright-cli`](./playwright-cli.md) | Testa no navegador: clica, preenche, tira print | `microsoft/playwright-cli` |

## Instalar

```bash
npx -y skills add obra/superpowers --skill verification-before-completion -a antigravity -a claude-code -y
npx -y skills add mattpocock/skills --skill code-review -a antigravity -a claude-code -y
npx -y skills add getsentry/skills --skill security-review -a antigravity -a claude-code -y
npx -y skills add microsoft/playwright-cli --skill playwright-cli -a antigravity -a claude-code -y
```

No Claude Code já existe um `/code-review` nativo; instale o do mattpocock só se quiser a revisão contra a especificação.
