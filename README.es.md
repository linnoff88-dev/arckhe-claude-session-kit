# claude-session-kit

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Claude Session Kit](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

Kit para mantener las sesiones de Claude Code optimizadas: **statusline con cuota real**
(5 h, semanal general y semanal por modelo) + **tres skills de sesiÃ³n** + **plan
de optimizaciÃ³n** que conecta ambas cosas.

```
statusline/
  PROMPT.md               prompt para instalar/configurar la statusline
  statusline-command.sh   el script (bash + jq + curl)
  settings-snippet.json   fragmento de ~/.claude/settings.json
skills/
  PROMPT-instalar.md      prompt para instalar las skills
  session-statusline/     checkpoint rÃ¡pido a mitad del trabajo
  memory-audit/           auditorÃ­a de memoria y CLAUDE.md
  session-handoff/        resumen estructurado antes de /clear
  maestro-roteador/       elige modelo y esfuerzo antes de despachar (cuando la cuota se reduce)
  fable-mindset/          procesa los JSONL de las sesiones y genera un playbook por modelo
PLANO-OTIMIZACAO.md       el ciclo checkpoint â†’ audit â†’ handoff y los disparadores
```

## Statusline

```
nmaldaner@host:~/proj  Fable 5.1/medium  ctx 41%  5h:2%â†’19:10  w:69% F:80%!â†’14/09 21:00  d:40.9M
```

`w:` es la cuota semanal de todos los modelos; `F:` es la cuota semanal **del modelo
en uso** (la API envÃ­a `weekly_scoped`), con `!` cuando estÃ¡ en alerta. Es la `F:`
la que bloquea primero; el script anterior solo mostraba la `w:` y por eso parecÃ­a
que "no se actualizaba".

InstalaciÃ³n: pega `statusline/PROMPT.md` en una sesiÃ³n de Claude Code, o hazlo
manualmente: copia el script a `~/.claude/statusline-command.sh` y agrega el bloque de
`settings-snippet.json` a `~/.claude/settings.json`.

## Skills

Pega `skills/PROMPT-instalar.md` en una sesiÃ³n, o copia las carpetas a
`~/.claude/skills/`. La divisiÃ³n del trabajo y los disparadores estÃ¡n en `PLANO-OTIMIZACAO.md`.

Las tres primeras forman el ciclo (checkpoint â†’ audit â†’ handoff). Las otras dos
son complementarias: `maestro-roteador` decide el modelo/esfuerzo cuando la barra muestra `F:` en
alerta, y `fable-mindset` mide cÃ³mo trabaja cada modelo a partir de los mismos JSONL
que alimentan la `d:` de la barra.

## TeorÃ­a detrÃ¡s

El curso **Mestre em Contexto e Tokens** (https://linnoff88-dev.github.io/ es la
base de este kit: relectura del contexto, prompt caching, rutina de `/clear` y
`/compact`, handoff estructurado y subagentes. El kit es la versiÃ³n en herramientas del curso.

Plugins de terceros compatibles con el ciclo (no incluidos): `context-mode`,
`claude-mem`, `claudex`.

## Requisitos

Claude Code con inicio de sesiÃ³n OAuth (claude.ai), `jq`, `curl`. El script lee el token de
`~/.claude/.credentials.json` localmente; nada sale de la mÃ¡quina aparte de la llamada
al endpoint oficial de uso.

Proyecto de investigaciÃ³n/educaciÃ³n â€” ARCKHÉ.
