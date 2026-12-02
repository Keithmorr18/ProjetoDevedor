> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §7](07-arquitetura-tecnica.md)

# 14. TDD — Documento Técnico de Design (Arquitetura Técnica)

> **Objetivo:** ser o "como implementar" do GDD §7. Cada bloco vira tarefa no M0/M1. Status: **planejado** (código ainda não iniciado).

## 14.1 Restrições inegociáveis (do GDD)

| # | Restrição | Origem |
|---|-----------|--------|
| R1 | React nunca toca GameObjects; Phaser nunca importa React — só EventBus + serviços TS | §7.1 |
| R2 | TS strict, zero `any` em eventos/entidades | REQ-NF-001 |
| R3 | Balanceamento só em `game/data/*.json` | §2.11 |
| R4 | Textos só via chaves i18n `pt-BR.json` | REQ-NF-005 |
| R5 | Feedback de golpe < 100 ms após input | REQ-F-002 |
| R6 | Retry < 3 s mantendo R$ ganho | MEC-012 |
| R7 | Nenhum áudio antes do gesto do usuário (desbloqueio) | §6.3 |
| R8 | HUD ≤ 10 Hz; sem re-render por frame | EVT-002 |
| R9 | `core/` puro com cobertura ≥ 80% | REQ-NF-007 |

## 14.2 Módulos e responsabilidades

| Módulo | Caminho | Dono | Depende de |
|--------|---------|------|-----------|
| UI Shell | `src/ui/**`, `src/App.tsx` | React | store, i18n, EventBus |
| Store | `src/store/useStore.ts` (Zustand) | React | persist (settings) |
| EventBus | `src/game/EventBus.ts` | compartilhado | — |
| Phaser bootstrap | `src/game/PhaserGame.tsx` | React ↔ Phaser | config, EventBus |
| GameScene | `src/game/scenes/GameScene.ts` | Phaser | systems, entities, data |
| Systems | `src/game/systems/*` | Phaser | core/, data/ |
| FSMs | `src/game/state-machines/*` | Phaser | — |
| Lógica pura | `src/core/*` | neutro | — |
| Dados | `src/game/data/*.json` | neutro | — |
| Serviços | `src/services/*` | React | localStorage |

## 14.3 Contrato de eventos (implementação)

- Padrão: **Observer tipado** — `EventBus.emit<K extends keyof GameEvents>(key, payload)` + `on`/`off` genéricos.
- Regras de vida: todo subscriber faz `off()` no `shutdown`/`useEffect` cleanup. Checklist obrigatório em PR (RSK-04).
- Throttle: emissor de `game:hud` acumula estado e envia no máx. **10 Hz** (ou sob mudança de objetivo/pedido).
- Payloads imutáveis (readonly); proibido guardar referência a GameObject no store React.

```ts
// Padrão mínimo aceito (ilustração)
const off = EventBus.on('game:level-end', (p) => { /* … */ });
scene.events.once('shutdown', off);
```

## 14.4 GameScene parametrizada (ADR-05)

- **Uma cena** `GameScene` com `init(data: { levelId: 'lvl-01'|'lvl-02'|'lvl-03' })`.
- Diferenças por nível ficam em `systems/` + `levels.json` (spawn, timer, objetivo), **nunca** duplicando a cena.
- Retry = `scene.restart({ levelId })` (< 3 s). Sair pro menu = `scene.stop()`.

## 14.5 FSMs — especificação de implementação

| FSM | Estados | Transições-chave | Arquivo previsto |
|-----|---------|------------------|------------------|
| Player | idle, run, jump, fall, punch, kick, upper, dive, carry_idle, carry_run, hurt, down | conforme §3.1 | `state-machines/playerFSM.ts` |
| Client | waiting, served, spawn_fúria, chase, attack, recover | paciência 0 → fúria | `state-machines/clientFSM.ts` |
| Karen | fase1: walk, bolsada, grito, chamar_cliente; fase2: +investida | < 50% HP | `state-machines/karenFSM.ts` |

Regras: transições são **funções puras** testáveis (evento, estadoAtual, contexto) → FSM de lógica separada do estado visual.

## 14.6 Física e colisão (Arcade)

- Gravidade 1400 px/s²; bodies: player 28×52, enemy 28×48, tiles 32×32.
- Layers: `ground`, `platform` (one-way), `player`, `enemy`, `npc`, `hazard`, `pickup`, `exit`, `counter`.
- Combate = **overlap por distância** (não empurrão físico). Hitboxes retangulares, tudo em função de `delta`.
- Debug: `?debug=1` → FPS, bodies, cheats (HP infinito, +R$, pular fase), seed.

## 14.7 Pipeline de build e CI

| Etapa | Ferramenta | Gate |
|-------|-----------|------|
| Lint | ESLint + Prettier | falha PR |
| Tipos | `tsc --noEmit` | falha PR |
| Unit | Vitest (`core/` ≥ 80%) | falha PR |
| E2E | Playwright (fluxo Dia 1) | falha PR (M2+) |
| Bundle | checagem de tamanho (gzip < 500 KB s/ Phaser) | falha PR |
| Deploy | `dist/` zipado → itch.io, `base: './'` | manual (M4) |

Chunks: `manualChunks` = phaser | react | vendor. `index.html` sem cache; assets com hash.

## 14.8 Persistência

- `pd_settings_v1` (áudio, teclas, qualidade, a11y) e `pd_save_v1` (dia, levelIndex, saldo, best, flags).
- Migração por versão (`migrate()`), fallback seguro: save corrompido → novo jogo + toast, **sem crash**.

## 14.9 Definição de pronto (para cada tarefa técnica)

- [ ] REQ e TST vinculados citados no PR
- [ ] Tipos + lint + testes verdes
- [ ] Unsub/pausa verificados (ciclo de vida Phaser)
- [ ] Dados em JSON, textos em i18n
- [ ] 60 FPS sem regressão (medido com `?debug=1`)
- [ ] Sem `console.log` no merge
