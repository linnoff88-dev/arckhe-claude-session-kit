# Plano de otimizaÃ§Ã£o de sessÃ£o (Claude Code)

Objetivo: gastar menos contexto e menos cota, e nunca perder o fio ao dar `/clear`.
As trÃªs skills deste repo formam um ciclo; a statusline Ã© o sensor que diz
quando disparar cada uma.

## O ciclo

```
  trabalhar â”€â”€â–º ctx sobe â”€â”€â–º [checkpoint] â”€â”€â–º continuar
                                 â”‚
                 ctx > 60% ou "ruidoso" â”€â”€â–º [memory-audit] â”€â”€â–º compactar / apagar
                                 â”‚
                 vai dar /clear â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º [session-handoff] â”€â”€â–º /clear â”€â”€â–º colar handoff
```

## Gatilhos, lidos da statusline

| leitura na barra | aÃ§Ã£o |
|---|---|
| `ctx` atÃ© 40% | seguir; nada a fazer |
| `ctx` 40â€“60% | `checkpoint` (session-statusline) â€” decidir se compacta |
| `ctx` > 60% ou saÃ­da ficando repetitiva | `analise a memÃ³ria` (memory-audit) â†’ aplicar o "plano de enxugamento" â†’ `/compact` |
| `ctx` > 80% | `handoff` (session-handoff) â†’ `/clear` â†’ colar o handoff na sessÃ£o nova |
| `5h:` > 80% | parar tarefas pesadas; usar `5hâ†’HH:MM` pra planejar o retorno |
| `F:` (semanal por modelo) com `!` | `maestro-roteador` decide o que vai pra modelo mais barato (`/model` ou subagente); o resto espera o reset `â†’dd/mm HH:MM` |
| `w:` > 90% | sÃ³ o essencial atÃ© o reset |

## Regras de higiene por sessÃ£o

1. **Uma sessÃ£o, um assunto.** Assunto novo â†’ `handoff` + `/clear`. Misturar Ã© o que incha o contexto.
2. **Checkpoint a cada bloco de trabalho** (uns 30â€“45 min ou ao fechar uma etapa). Custa pouco e evita a auditoria grande.
3. **MemÃ³ria durÃ¡vel sÃ³ do que muda comportamento futuro.** O memory-audit separa: durÃ¡vel / curta / handoff / ruÃ­do. SÃ³ o durÃ¡vel vai pra `~/.claude/projects/<proj>/memory/` ou pro `CLAUDE.md`.
4. **Handoff Ã© chat-only e vai pro prÃ³ximo agente, nÃ£o pra vocÃª.** Caminhos absolutos, IDs de processos em background, comando de verificaÃ§Ã£o. Sem retro.
5. **Subagentes pra leitura pesada.** Logs, diffs grandes, exploraÃ§Ã£o ampla â†’ Agent/Explore, e sÃ³ a conclusÃ£o volta pro contexto principal.
6. **NÃ£o adivinhar cota dentro da conversa.** O modelo nÃ£o vÃª cota; quem vÃª Ã© a statusline (script deste repo). As skills tÃªm regra explÃ­cita de nÃ£o inventar esses nÃºmeros.

## O que medir pra saber se estÃ¡ funcionando

- SessÃµes que terminam com `/clear` **sem** handoff â†’ meta: zero.
- `ctx` mÃ©dio no momento do `/clear` â†’ meta: abaixo de 80%.
- Quantas vezes por semana a `F:` ganha `!` â†’ se for sempre, o problema Ã© volume, nÃ£o organizaÃ§Ã£o.

## Medir de verdade

`fable-mindset` lÃª os mesmos JSONL que a barra usa pro `d:` e mostra, por modelo, quantas
chamadas de ferramenta, quanto contexto por turno e onde o trabalho travou. Rodar uma vez
por semana responde "o problema Ã© volume ou organizaÃ§Ã£o?" com nÃºmero, nÃ£o com impressÃ£o.

## Base teÃ³rica

Curso **Mestre em Contexto e Tokens**: https://linnoff88-dev.github.io/ â€” trilhas T2 (rotina
de `/clear` e `/compact`), T3 (handoff) e T4 (subagentes) sÃ£o o que este plano operacionaliza.

## PendÃªncias / ideias

- Hook `PreCompact` que roda a session-statusline automaticamente antes do `/compact`.
- Statusline colorir `ctx` (verde/Ã¢mbar/vermelho) nos cortes 40/60/80.
- Skill Ãºnica "session-audit" que encadeia checkpoint â†’ memory-audit â†’ handoff numa chamada sÃ³, pra quem nÃ£o quer lembrar de trÃªs nomes.
