# Claude Code na prática

Skill em português que ensina a usar o Claude Code no seu próprio projeto e revisa a sua configuração.

Ela parte da palestra de dicas do Boris, criador do Claude Code, e corrige o que mudou desde então. Conferida na documentação oficial em 21/12/2026.

## Instalar

Precisa do [Git](https://git-scm.com/) e do [Claude Code](https://code.claude.com/docs/en/setup).

**Windows (PowerShell)**

```powershell
git clone https://github.com/jimmyotto30-boop/claude-code-na-pratica.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force claude-code-na-pratica\skills\claude-code-na-pratica "$HOME\.claude\skills\"
```

**macOS, Linux ou WSL**

```bash
git clone https://github.com/jimmyotto30-boop/claude-code-na-pratica.git
mkdir -p ~/.claude/skills
cp -r claude-code-na-pratica/skills/claude-code-na-pratica ~/.claude/skills/
```

Depois abra uma sessão nova do Claude Code.

## Usar

| Digite | O que acontece |
| :- | :- |
| `/claude-code-na-pratica aula` | Dá uma lição por vez, com exercício no seu projeto |
| `/claude-code-na-pratica revisar` | Lê a configuração e sugere até três melhorias, sem alterar nada antes de você escolher |
| `/claude-code-na-pratica ainda-vale atalho #` | Diz se uma dica antiga ainda funciona |

Também dá para pedir em português: "me ensina a usar o Claude Code".

## O que mudou desde a palestra

- O atalho `#` para memória saiu. Peça: "anote no CLAUDE.md que...".
- Ctrl+R virou busca no histórico. A saída completa agora é Ctrl+O.
- `/allowed-tools` virou `/permissions`.
- Comandos próprios foram unidos às skills.
- `claude --worktree` cria cópias isoladas para trabalhar em paralelo.

[Comparação completa](skills/claude-code-na-pratica/references/palestra-vs-hoje.md) · [As 10 lições](skills/claude-code-na-pratica/references/licoes.md) · [Modelos para copiar](skills/claude-code-na-pratica/references/modelos.md)

## Fontes

- [Documentação do Claude Code](https://code.claude.com/docs/en/best-practices)
- [Histórico de versões](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- Palestra do Boris, da Anthropic, vista [nesta publicação no X](https://x.com/akhilesh9235/status/2134676901214257174)

Projeto independente, sem vínculo com a Anthropic. O texto é próprio e não inclui a transcrição da palestra.

## Licença

[MIT](LICENSE): pode usar, alterar e redistribuir, mantendo o crédito.
