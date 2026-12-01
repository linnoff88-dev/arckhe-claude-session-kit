ï»¿# Plano de otimizaêÂ§êÂ£o de sessêÂ£o (Claude Code)

Objetivo: gastar menos contexto e menos cota, e nunca perder o fio ao dar `/clear`.
As trêÂªs skills deste repo formam um ciclo; a statusline êÂ© o sensor que diz
quando disparar cada uma.

## O ciclo

```
  trabalhar ê¢ââ¬ê¢ââ¬ê¢âÂº ctx sobe ê¢ââ¬ê¢ââ¬ê¢âÂº [checkpoint] ê¢ââ¬ê¢ââ¬ê¢âÂº continuar
                                 ê¢ââ
                 ctx > 60% ou "ruidoso" ê¢ââ¬ê¢ââ¬ê¢âÂº [memory-audit] ê¢ââ¬ê¢ââ¬ê¢âÂº compactar / apagar
                                 ê¢ââ
                 vai dar /clear ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂº [session-handoff] ê¢ââ¬ê¢ââ¬ê¢âÂº /clear ê¢ââ¬ê¢ââ¬ê¢âÂº colar handoff
```

## Gatilhos, lidos da statusline

| leitura na barra | aêÂ§êÂ£o |
|---|---|
| `ctx` atêÂ© 40% | seguir; nada a fazer |
| `ctx` 40ê¢â¬â60% | `checkpoint` (session-statusline) ê¢â¬â decidir se compacta |
| `ctx` > 60% ou saêÂ­da ficando repetitiva | `analise a memêÂ³ria` (memory-audit) ê¢â â aplicar o "plano de enxugamento" ê¢â â `/compact` |
| `ctx` > 80% | `handoff` (session-handoff) ê¢â â `/clear` ê¢â â colar o handoff na sessêÂ£o nova |
| `5h:` > 80% | parar tarefas pesadas; usar `5hê¢â âHH:MM` pra planejar o retorno |
| `F:` (semanal por modelo) com `!` | `maestro-roteador` decide o que vai pra modelo mais barato (`/model` ou subagente); o resto espera o reset `ê¢â âdd/mm HH:MM` |
| `w:` > 90% | sêÂ³ o essencial atêÂ© o reset |

## Regras de higiene por sessêÂ£o

1. **Uma sessêÂ£o, um assunto.** Assunto novo ê¢â â `handoff` + `/clear`. Misturar êÂ© o que incha o contexto.
2. **Checkpoint a cada bloco de trabalho** (uns 30ê¢â¬â45 min ou ao fechar uma etapa). Custa pouco e evita a auditoria grande.
3. **MemêÂ³ria durêÂ¡vel sêÂ³ do que muda comportamento futuro.** O memory-audit separa: durêÂ¡vel / curta / handoff / ruêÂ­do. SêÂ³ o durêÂ¡vel vai pra `~/.claude/projects/<proj>/memory/` ou pro `CLAUDE.md`.
4. **Handoff êÂ© chat-only e vai pro prêÂ³ximo agente, nêÂ£o pra vocêÂª.** Caminhos absolutos, IDs de processos em background, comando de verificaêÂ§êÂ£o. Sem retro.
5. **Subagentes pra leitura pesada.** Logs, diffs grandes, exploraêÂ§êÂ£o ampla ê¢â â Agent/Explore, e sêÂ³ a conclusêÂ£o volta pro contexto principal.
6. **NêÂ£o adivinhar cota dentro da conversa.** O modelo nêÂ£o vêÂª cota; quem vêÂª êÂ© a statusline (script deste repo). As skills têÂªm regra explêÂ­cita de nêÂ£o inventar esses nêÂºmeros.

## O que medir pra saber se estêÂ¡ funcionando

- SessêÂµes que terminam com `/clear` **sem** handoff ê¢â â meta: zero.
- `ctx` mêÂ©dio no momento do `/clear` ê¢â â meta: abaixo de 80%.
- Quantas vezes por semana a `F:` ganha `!` ê¢â â se for sempre, o problema êÂ© volume, nêÂ£o organizaêÂ§êÂ£o.

## Medir de verdade

`fable-mindset` lêÂª os mesmos JSONL que a barra usa pro `d:` e mostra, por modelo, quantas
chamadas de ferramenta, quanto contexto por turno e onde o trabalho travou. Rodar uma vez
por semana responde "o problema êÂ© volume ou organizaêÂ§êÂ£o?" com nêÂºmero, nêÂ£o com impressêÂ£o.

## Base teêÂ³rica

Curso **Mestre em Contexto e Tokens**: https://linnoff88-dev.github.io/arckhe-claude-session-kit/ ê¢â¬â trilhas T2 (rotina
de `/clear` e `/compact`), T3 (handoff) e T4 (subagentes) sêÂ£o o que este plano operacionaliza.

## PendêÂªncias / ideias

- Hook `PreCompact` que roda a session-statusline automaticamente antes do `/compact`.
- Statusline colorir `ctx` (verde/êÂ¢mbar/vermelho) nos cortes 40/60/80.
- Skill êÂºnica "session-audit" que encadeia checkpoint ê¢â â memory-audit ê¢â â handoff numa chamada sêÂ³, pra quem nêÂ£o quer lembrar de trêÂªs nomes.
