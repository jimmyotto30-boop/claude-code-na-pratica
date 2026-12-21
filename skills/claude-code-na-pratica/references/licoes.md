# Lições

Cada lição leva de 5 a 15 minutos. Troque os trechos entre `<>` por nomes reais do projeto.

## 1. Instalar e abrir

**Ideia:** o Claude Code trabalha dentro da pasta em que você o abre.

Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
macOS, Linux ou WSL: `curl -fsSL https://claude.ai/install.sh | bash`

**Exercício:** abra o terminal na pasta do projeto, digite `claude` e entre na sua conta. Depois rode `/powerup` para ver as lições animadas oficiais.

**Pronto quando:** a pessoa consegue mandar uma mensagem e receber resposta.

## 2. Perguntar antes de mudar

**Ideia:** perguntas não alteram nada e mostram o que o Claude entende do projeto.

**Exercício:**

```text
Explique o que este projeto faz e por onde ele começa a rodar. Cite os arquivos.
```

```text
Por que <arquivo ou função> foi feito desse jeito? Olhe o histórico do Git.
```

**Pronto quando:** a pessoa abriu um dos arquivos citados e conferiu a resposta.

## 3. Pedir com clareza

**Ideia:** diga onde está, o que acontece e como saber que ficou certo.

Fraco: `arruma o login`
Bom: `quem fica parado muito tempo não consegue entrar de novo. Veja <pasta do login>, crie um teste que mostre o erro e corrija.`

**Exercício:** reescreva um pedido real com essas três partes. Se ainda não sabe bem o que quer:

```text
Quero <ideia>. Me entreviste até conseguir escrever a especificação e salve em SPEC.md.
```

**Pronto quando:** o pedido tem lugar, sintoma e critério de pronto.

## 4. Planejar mudanças grandes

**Ideia:** corrigir um plano custa menos que corrigir código pronto. Para mudança pequena, pule.

**Exercício:**

```text
/plan <mudança que mexe em vários arquivos>
```

**Pronto quando:** a pessoa mudou ou aprovou o plano antes do código.

## 5. Dar um jeito de conferir

**Ideia:** sem teste, "parece pronto" é tudo que o Claude tem. Com um teste, ele roda, lê o erro e corrige sozinho.

Serve teste automático, build, verificador de código ou captura de tela ao lado do desenho.

**Exercício:**

```text
Faça <mudança>. Depois rode <comando de teste> e continue até passar. Mostre o comando e a saída.
```

**Pronto quando:** a resposta traz a saída do teste, e não só "tudo passou".

## 6. Escrever um CLAUDE.md curto

**Ideia:** ele é lido em toda sessão. Só entra o que o código não mostra.

**Exercício:** rode `/init`, apague o que o Claude descobriria sozinho e confirme com `/context all` que o arquivo carregou. O modelo está em [modelos.md](modelos.md).

**Pronto quando:** cada linha passa neste teste: "ele acharia isso lendo o código?". Se sim, a linha sai.

## 7. Transformar regra em trava

**Ideia:** `CLAUDE.md` orienta; permissão e hook obrigam.

**Exercício:** escolha uma regra que nunca pode falhar, como não ler `.env`, e coloque em `.claude/settings.json`. Use o modelo e teste pedindo ao Claude para abrir um arquivo bloqueado **sem segredo real dentro**.

**Pronto quando:** a pessoa viu o bloqueio acontecer.

## 8. Ligar suas ferramentas

**Ideia:** se existe programa de terminal, como o `gh` do GitHub, costuma ser o caminho mais simples. Senão, use MCP, o padrão que liga o Claude a outros sistemas.

**Exercício:**

```text
Use o programa <nome>. Rode <nome> --help para aprender e depois <tarefa>.
```

**Pronto quando:** o Claude concluiu uma tarefa com a ferramenta. Só ligue MCP de quem você confia.

## 9. Criar uma skill

**Ideia:** procedimento repetido vira arquivo, e você chama pelo nome.

**Exercício:** pegue algo que você explicou duas vezes e peça:

```text
Crie uma skill em .claude/skills/<nome>/SKILL.md com este procedimento: <passos>.
```

**Pronto quando:** `/<nome>` funciona em uma sessão nova.

## 10. Trabalhar em paralelo e em scripts

**Ideia:** cada sessão em sua própria cópia do projeto evita que uma atrapalhe a outra.

**Exercício:** com o projeto no Git, abra dois terminais:

```bash
claude --worktree tarefa-a
claude --worktree tarefa-b
```

Para usar em script, com limite de passos:

```bash
git status | claude -p "Resuma estas mudanças" --output-format json --max-turns 5
```

**Pronto quando:** as duas tarefas terminaram em branches separadas e a pessoa revisou antes de juntar.
