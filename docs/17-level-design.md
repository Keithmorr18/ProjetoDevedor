> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §3.4–3.5](03-conteudo-do-jogo.md)

# 17. Level Design — LVL-01, LVL-02, LVL-03

> **Objetivo:** design executável de cada fase do Dia 1 para produção no **Tiled** (`.tmj`, tiles 32×32, camadas nomeadas: `ground`, `platform`, `collision`, `objects`, `decor`, `spawn`, `exit`, `counter`, `hazard`).

## 17.0 Princípios comuns (teaching moments)

1. **Ler em 3 s** — objetivo, saída e perigo visíveis desde o spawn.
2. **Tensão ↔ descanso** — picos intercalados com respiros de ~10 s.
3. **Ensinar antes de cobrar** — placa + tentativa segura + cobrança real depois.

Ritmo do Dia 1: tutorial calmo → rush lanchonete → respiro loja → resgate tenso → respiro loja → clímax Karen.

---

## 17.1 LVL-01 — Lanchonete do Seu Zé

| Campo | Valor |
|-------|-------|
| Objetivo | Sobreviver **180 s** servindo pedidos |
| Ensinac | mover/pular, soco/chute, combo ingrediente→golpe, paciência |
| Largura | 1600 px [SUPOSIÇÃO] |
| Duração | 4–6 min (com tutorial) |
| Derrota | HP do João = 0 (retry < 3 s, mantém R$) |

### Layout

```text
[entrada esq.] ── balcão CENTRAL (layer counter) ── [entrada dir.]
     zona de jogo (1 tile de profundidade p/ "profundidade" de beat'em up)
     plataforma one-way opcional atrás do balcão (voadora)
     spawn de clientes: alternando esquerda/direita
```

### Curva de pedidos

| Tempo | Pedidos | Clientes máx. |
|-------|---------|---------------|
| Tutorial (≤ 90 s) | 1 item → 2 itens | 1 |
| 0:00–1:00 | 2 itens | 2 |
| 1:00–2:00 | 2–3 itens | 2 |
| 2:00–3:00 | 3–4 itens | 2 |

### Teaching moments

1. Placa "A/D = andar · W = pular" (tentativa segura, sem cliente).
2. Placa "J = soco (pão)" → primeiro pedido de 1 item.
3. Placa "W+J = uppercut (salada)" → pedido de 2 itens.
4. Libera o expediente (180 s) — clientes começam a chegar.

### Parâmetros (balance.json)

`diner.shift_time=180` · `client.patience=25` · `diner.pay_base=15` · `diner.tip_max=10` · máx. 2 clientes [SUPOSIÇÃO]

---

## 17.2 LVL-02 — Prédio em Chamas

| Campo | Valor |
|-------|-------|
| Objetivo | **Salvar 3 pessoas** em 180 s |
| Ensinac | interagir (E), carregar (−20% vel.), HP de terceiros, hazard |
| Largura | 1920 px — 3 salas [SUPOSIÇÃO] |
| Duração | 4–6 min |
| Derrota | tempo esgotado **OU** pessoa com HP 0 [SUPOSIÇÃO] |

### Layout (3 salas)

```text
[SPAWN] ── Sala 1 (fácil, perto da saída) ── Sala 2 (meio) ── Sala 3 (fundo, perto do fogo)
                                                        saída (exit) ──▶ à DIREITA
```

### Distribuição e ritmo

| Evento | Tempo | Efeito |
|--------|-------|--------|
| Início | 0 s | fogo estático; vítimas `panic` |
| Pico 1 | 60 s | fogo se espalha (novo tile de hazard) |
| Pico 2 | 120 s | +2 tiles de fogo; tensão máxima |
| Bônus | salvar com > 60 s restantes | +R$ 50 por pessoa |

- Vítimas: 1 na Sala 1, 1 na Sala 2, 1 na Sala 3 (longe→perto do fogo, para ensinar o caminho de volta).
- Fogo: 10 dps em 48 px; vítima HP 50 (só cai com exposição prolongada).
- HUD: "Salvos X/3" + seta até a saída ao carregar + mini-barras de HP das vítimas próximas.

---

## 17.3 LVL-03 — Arena: Karen Quer o Gerente

| Campo | Valor |
|-------|-------|
| Objetivo | Zerar **300 HP** da Karen |
| Ensinac | boss com fases, telegraphs de 600 ms, adds |
| Arena | 1280×720 sem buracos; 2 plataformas laterais one-way [SUPOSIÇÃO] |
| Duração | 3–5 min |
| Derrota | HP do João = 0 (retry com HP cheio, sem custo) |

### Layout

```text
        [plataforma esq. one-way]          [plataforma dir. one-way]
━━━━━━ chão (sem buracos) ━━━━━━
        SPAWN JOÃO (centro-esquerda)   ·   SPAWN KAREN (centro-direita)
```

### Fases

| Fase | HP | Kit | Telegraph |
|------|----|-----|-----------|
| 1 | 300→150 | walk, bolsada (14), grito (10), chamar_cliente (até 2 adds, máx. 1×/20 s) | 600 ms (pose + som + indicador) |
| 2 | < 150 | + investida (16), +30% velocidade | 600 ms |

- Recompensa: **R$ 150** + fim do Dia 1.
- Juice da fase 2: zoom-punch 1,05×/300 ms + shake 8 px (desligável em "reduzir movimento").

---

## 17.4 Checklist de publicação de cada fase

- [ ] Carrega do `.tmj` com camadas nomeadas validadas
- [ ] Bounds da câmera corretos (sem sair do mapa)
- [ ] Objetivo + saída + perigo legíveis em 3 s
- [ ] Pico/respiro conferidos contra a curva acima
- [ ] Parâmetros só via `balance.json`
- [ ] Retry < 3 s testado na derrota
- [ ] `?debug=1` sem warnings de física
