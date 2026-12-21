# O que a palestra disse e o que vale hoje

Conferido em 21/12/2026 na documentação oficial e no histórico de versões. Os tempos são do vídeo de 27:52.

## Mudou ou saiu

| Tempo | Na palestra | Hoje |
| :- | :- | :- |
| 00:52 | Instalar exige Node.js | **Mudou.** Há instalador próprio, sem Node.js. A versão npm continua disponível e pede Node.js 18 ou mais novo. |
| 03:19 | Escolher ferramentas liberadas para não aprovar toda hora | **Mudou.** O comando `/allowed-tools` virou `/permissions`. Além disso, sessões novas no terminal e no VS Code começam em modo automático quando ele está disponível: um classificador avalia as ações no lugar da pessoa. |
| 03:35 | Ditar pelo recurso do macOS | **Ampliado.** Existe `/voice` no próprio Claude Code (precisa de conta Claude.ai). |
| 09:00 | Não precisa de modo de planejamento, basta pedir um plano | **Vale, com atalho.** Pedir em texto funciona. `/plan` também faz isso. |
| 14:12 | Comandos próprios em `.claude/commands/` | **Mudou.** Foram unidos às skills. Os arquivos antigos funcionam, mas para algo novo use `.claude/skills/<nome>/SKILL.md`. |
| 17:39 e 19:14 | Digitar `#` para guardar algo na memória | **Saiu** na versão 2.0.70. Peça em texto: "anote no CLAUDE.md que...". Também existe memória automática; veja em `/memory`. |
| 18:51 | Shift+Tab liga a aceitação de edições | **Mudou.** Agora alterna entre os modos de permissão: manual, aceitar edições, planejar e automático, conforme o que estiver disponível. |
| 20:14 | Esc duas vezes volta no histórico | **Ampliado.** Com a caixa vazia, abre o `/rewind`, que restaura conversa e código. Com texto na caixa, limpa o texto. Não substitui o Git: arquivos alterados só por comandos de terminal não são restaurados. |
| 20:25 | Ctrl+R mostra a saída completa | **Mudou.** Agora é Ctrl+O. Ctrl+R busca nos pedidos anteriores. |
| 20:39 | SDK do Claude Code | **Mudou de nome** para Agent SDK. `claude -p` continua, e há pacotes para Python e TypeScript. |
| 22:51 | Várias cópias do projeto ou git worktrees, montados à mão | **Ficou pronto.** `claude --worktree <nome>` cria a cópia isolada. `claude agents` acompanha sessões em segundo plano. |

## Continua valendo

| Tempo | Dica |
| :- | :- |
| 04:05 | Começar com perguntas sobre o código. |
| 05:51 | Perguntar o motivo de algo e mandar olhar o histórico do Git. |
| 08:22 | Pedir ideias e um plano antes de uma mudança grande. |
| 09:58 | Ensinar uma ferramenta de terminal mandando ler o `--help`. |
| 11:02 | Dar um jeito de conferir o trabalho. A documentação atual trata isso como um dos pontos centrais. |
| 12:22 | `CLAUDE.md` na raiz, curto e no Git. `CLAUDE.local.md` é só seu e fica fora do Git. |
| 13:30 | `CLAUDE.md` em subpastas, carregado quando o Claude mexe nelas. |
| 14:51 | Citar arquivos com `@`. |
| 16:42 | `.mcp.json` no Git para a equipe usar as mesmas ferramentas. |
| 19:28 | `!` no começo roda um comando e põe a saída na conversa. Hoje o Claude também responde a ela. |
| 19:51 | Esc interrompe e mantém o que já foi feito. |

## Refinado depois

- **O que pôr no `CLAUDE.md`:** a palestra cita comandos, decisões e arquivos importantes. A orientação atual é mais rígida: deixe de fora o que o Claude descobre lendo o código, como a estrutura de pastas. Mire em menos de 200 linhas.
- **Regra que não pode falhar:** texto no `CLAUDE.md` é orientação. Use regra `deny` ou hook quando não puder haver exceção.
- **"Pense bastante":** não é um comando. O esforço se ajusta em `/effort`; `ultrathink` vale para um pedido só.
- **LETRAS MAIÚSCULAS e "IMPORTANTE":** não resolvem uma regra ignorada. Encurte o arquivo ou use um hook.

## Afirmações da palestra que não verificamos

São relatos do palestrante sobre a Anthropic naquela época, não medições nossas: integração de novos técnicos de 2 a 3 semanas para 2 a 3 dias (04:43) e cerca de 80% dos técnicos usando todo dia (26:54). A aposta de que as pessoas deixariam de usar editores de código até o fim daquele ano (26:08) era uma previsão.
