# Design

| Skill | O que faz | Origem |
| --- | --- | --- |
| [`design-taste-frontend`](./taste-skill.md) | Bom gosto em sites e landing pages: direção de arte que tira a cara de IA | `Leonxlnx/taste-skill` |
| [`impeccable`](./impeccable.md) | Critica e dá acabamento em qualquer interface; gera o `DESIGN.md` | `pbakaus/impeccable` |
| `frontend-design` | Escolhe direção visual e tipografia ao criar uma UI nova | `anthropics/skills` |
| [`frontend-design-direction`](./frontend-design-direction/SKILL.md) | Define a direção de design conforme o domínio do produto, antes de codar | `ECC (cópia local)` |
| [`make-interfaces-feel-better`](./make-interfaces-feel-better/SKILL.md) | Detalhes finos: espaçamento, sombras, bordas, área de clique, estados | `ECC (cópia local)` |
| [`image-to-code`](./image-to-code.md) | Transforma imagem de referência em código fiel | `Leonxlnx/imagegen-skills` |
| [`web-design-guidelines`](./web-design-guidelines.md) | Audita o código da UI: acessibilidade, foco, contraste, formulários | `vercel-labs/agent-skills` |
| `pick-ui-library` | Ajuda a escolher a biblioteca de componentes | `emilkowalski/skills` |
| [`awesome-design-md`](./awesome-design-md.md) | Biblioteca de `DESIGN.md` de marcas conhecidas (referência, não é skill instalada por este comando) | `VoltAgent/awesome-design-md` |
| [`high-end-visual-design`](./soft-skill.md) | Opcional: estilo suave, muito espaço em branco | `Leonxlnx/taste-skill-classics` |
| [`stitch-design-taste`](./stitch-skill.md) | Opcional: `DESIGN.md` para o Google Stitch | `Leonxlnx/taste-skill-classics` |
| [`redesign-existing-projects`](./redesign-skill.md) | Aposentada: já está dentro da `design-taste-frontend` | `Leonxlnx/taste-skill` |

## Instalar

```bash
npx -y skills add Leonxlnx/taste-skill --skill design-taste-frontend -a antigravity -a claude-code -y
npx -y skills add pbakaus/impeccable --skill impeccable -a antigravity -a claude-code -y
npx -y skills add anthropics/skills --skill frontend-design -a antigravity -a claude-code -y
npx -y skills add ./skills/design --skill frontend-design-direction --skill make-interfaces-feel-better -a antigravity -a claude-code -y
npx -y skills add emilkowalski/skills --skill pick-ui-library -a antigravity -a claude-code -y
npx -y skills add vercel-labs/agent-skills --skill web-design-guidelines -a antigravity -a claude-code -y
```

As demais (`image-to-code` e as opcionais) têm o comando no próprio `.md`. O comando `./skills/design` roda na raiz deste repo; de outro projeto, troque pelo caminho completo da pasta.

As cópias do ECC são da versão 2.2.3, licença MIT (arquivo `LICENSE` em cada pasta).
