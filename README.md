# claude-session-kit

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Claude Session Kit](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

Kit pra manter sessêÂµes do Claude Code enxutas: **statusline com cota real**
(5 h, semanal geral e semanal por modelo) + **trêÂªs skills de sessêÂ£o** + **plano
de otimizaêÂ§êÂ£o** que liga as duas coisas.

```
statusline/
  PROMPT.md               prompt pra instalar/configurar a statusline
  statusline-command.sh   o script (bash + jq + curl)
  settings-snippet.json   trecho do ~/.claude/settings.json
skills/
  PROMPT-instalar.md      prompt pra instalar as skills
  session-statusline/     checkpoint rêÂ¡pido no meio do trabalho
  memory-audit/           auditoria de memêÂ³ria e CLAUDE.md
  session-handoff/        resumo estruturado antes do /clear
  maestro-roteador/       escolhe modelo e esforêÂ§o antes de despachar (quando a cota aperta)
  fable-mindset/          minera os JSONL das sessêÂµes e gera playbook por modelo
PLANO-OTIMIZACAO.md       o ciclo checkpoint ê¢â â audit ê¢â â handoff e os gatilhos
```

## Statusline

```
nmaldaner@host:~/proj  Fable 5.1/medium  ctx 41%  5h:2%ê¢â â19:10  w:69% F:80%!ê¢â â14/09 21:00  d:40.9M
```

`w:` êÂ© a cota semanal de todos os modelos; `F:` êÂ© a cota semanal **do modelo
em uso** (a API manda `weekly_scoped`), com `!` quando estêÂ¡ em alerta. êâ° a `F:`
que bloqueia primeiro ê¢â¬â o script antigo sêÂ³ mostrava a `w:` e por isso parecia
"nêÂ£o atualizar".

InstalaêÂ§êÂ£o: cole `statusline/PROMPT.md` numa sessêÂ£o do Claude Code, ou faêÂ§a na
mêÂ£o: copie o script pra `~/.claude/statusline-command.sh` e adicione o bloco de
`settings-snippet.json` ao `~/.claude/settings.json`.

## Skills

Cole `skills/PROMPT-instalar.md` numa sessêÂ£o, ou copie as pastas pra
`~/.claude/skills/`. DivisêÂ£o de trabalho e gatilhos em `PLANO-OTIMIZACAO.md`.

As trêÂªs primeiras formam o ciclo (checkpoint ê¢â â audit ê¢â â handoff). As outras duas
sêÂ£o apoio: `maestro-roteador` decide modelo/esforêÂ§o quando a barra mostra `F:` em
alerta, e `fable-mindset` mede como cada modelo trabalha a partir dos mesmos JSONL
que alimentam o `d:` da barra.

## Teoria por trêÂ¡s

O curso **Mestre em Contexto e Tokens** (https://linnoff88-dev.github.io/ êÂ© a
base deste kit: releitura de contexto, prompt caching, rotina de `/clear` e
`/compact`, handoff estruturado e subagentes. O kit êÂ© a versêÂ£o ferramenta do curso.

Plugins de terceiros compatêÂ­veis com o ciclo (nêÂ£o incluêÂ­dos): `context-mode`,
`claude-mem`, `claudex`.

## Requisitos

Claude Code com login OAuth (claude.ai), `jq`, `curl`. O script lêÂª o token de
`~/.claude/.credentials.json` localmente; nada sai da mêÂ¡quina alêÂ©m da chamada
ao endpoint oficial de uso.

Projeto de pesquisa/educaêÂ§êÂ£o ê¢â¬â ARCKHê.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>