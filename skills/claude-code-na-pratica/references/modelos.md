# Modelos para copiar

Adapte ao projeto. Não cole comandos que o projeto não tem.

## CLAUDE.md

```markdown
# Comandos
- Instalar: <comando>
- Rodar um teste só: <comando>
- Verificar tudo: <comando>

# Decisões que não estão no código
- <decisão e motivo>

# Cuidados
- <pasta que parece abandonada, mas está em uso>
- <variável de ambiente exigida pelos testes; nunca o valor dela>
```

## Permissões: `.claude/settings.json`

```json
{
  "permissions": {
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"]
  }
}
```

`Read(./.env.*)` também bloqueia `.env.example`. Se o Claude precisa ler o exemplo, liste os arquivos secretos um a um.

A regra não impede que um script do projeto abra o arquivo. Para limitar também isso, veja `/sandbox` (macOS, Linux e WSL2).

## Só terminar quando a verificação passar

Junte a `.claude/settings.json`, com o comando real do projeto:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "<comando de verificação> 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

O código de saída 2 devolve o erro ao Claude e ele continua. Use uma verificação rápida, porque ela roda toda vez que ele tenta terminar.

## Regra para uma parte do projeto: `.claude/rules/api.md`

```markdown
---
paths:
  - "src/api/**/*.ts"
---
- <regra que só vale para esta pasta>
```

## Skill: `.claude/skills/<nome>/SKILL.md`

```markdown
---
name: <nome>
description: <o que faz e quando usar, com as palavras que a pessoa usaria>
disable-model-invocation: true
---
1. <passo>
2. <passo>
3. <como confirmar que deu certo>
```

Mantenha `disable-model-invocation: true` quando a skill publica, envia ou apaga algo: assim ela só roda quando alguém digita o nome.
