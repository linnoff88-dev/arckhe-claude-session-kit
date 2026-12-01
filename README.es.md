# claude-session-kit

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Claude Session Kit](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-claude-session-kit/

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-claude-session-kit/

Kit para mantener las sesiones de Claude Code optimizadas: **statusline con cuota real**
(5 h, semanal general y semanal por modelo) + **tres skills de sesiêÂ³n** + **plan
de optimizaciêÂ³n** que conecta ambas cosas.

```
statusline/
  PROMPT.md               prompt para instalar/configurar la statusline
  statusline-command.sh   el script (bash + jq + curl)
  settings-snippet.json   fragmento de ~/.claude/settings.json
skills/
  PROMPT-instalar.md      prompt para instalar las skills
  session-statusline/     checkpoint rêÂ¡pido a mitad del trabajo
  memory-audit/           auditorêÂ­a de memoria y CLAUDE.md
  session-handoff/        resumen estructurado antes de /clear
  maestro-roteador/       elige modelo y esfuerzo antes de despachar (cuando la cuota se reduce)
  fable-mindset/          procesa los JSONL de las sesiones y genera un playbook por modelo
PLANO-OTIMIZACAO.md       el ciclo checkpoint ê¢â â audit ê¢â â handoff y los disparadores
```

## Statusline

```
nmaldaner@host:~/proj  Fable 5.1/medium  ctx 41%  5h:2%ê¢â â19:10  w:69% F:80%!ê¢â â14/09 21:00  d:40.9M
```

`w:` es la cuota semanal de todos los modelos; `F:` es la cuota semanal **del modelo
en uso** (la API envêÂ­a `weekly_scoped`), con `!` cuando estêÂ¡ en alerta. Es la `F:`
la que bloquea primero; el script anterior solo mostraba la `w:` y por eso parecêÂ­a
que "no se actualizaba".

InstalaciêÂ³n: pega `statusline/PROMPT.md` en una sesiêÂ³n de Claude Code, o hazlo
manualmente: copia el script a `~/.claude/statusline-command.sh` y agrega el bloque de
`settings-snippet.json` a `~/.claude/settings.json`.

## Skills

Pega `skills/PROMPT-instalar.md` en una sesiêÂ³n, o copia las carpetas a
`~/.claude/skills/`. La divisiêÂ³n del trabajo y los disparadores estêÂ¡n en `PLANO-OTIMIZACAO.md`.

Las tres primeras forman el ciclo (checkpoint ê¢â â audit ê¢â â handoff). Las otras dos
son complementarias: `maestro-roteador` decide el modelo/esfuerzo cuando la barra muestra `F:` en
alerta, y `fable-mindset` mide cêÂ³mo trabaja cada modelo a partir de los mismos JSONL
que alimentan la `d:` de la barra.

## TeorêÂ­a detrêÂ¡s

El curso **Mestre em Contexto e Tokens** (https://linnoff88-dev.github.io/arckhe-claude-session-kit/ es la
base de este kit: relectura del contexto, prompt caching, rutina de `/clear` y
`/compact`, handoff estructurado y subagentes. El kit es la versiêÂ³n en herramientas del curso.

Plugins de terceros compatibles con el ciclo (no incluidos): `context-mode`,
`claude-mem`, `claudex`.

## Requisitos

Claude Code con inicio de sesiêÂ³n OAuth (claude.ai), `jq`, `curl`. El script lee el token de
`~/.claude/.credentials.json` localmente; nada sale de la mêÂ¡quina aparte de la llamada
al endpoint oficial de uso.

Proyecto de investigaciêÂ³n/educaciêÂ³n ê¢â¬â ARCKHê.
