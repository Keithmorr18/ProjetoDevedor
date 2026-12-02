> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §9](09-producao-gestao.md)

# 21. Plano de Produção

> **Objetivo:** executar o MVP do Dia 1 como **dev solo, sem prazo fixo** — por esforço relativo. Referência: 8 h/semana. **Atualize a coluna Status** a cada tarefa concluída.

## 21.1 Equipe e papéis (RACI simplificado)

| Área | Responsável | Apoio |
|------|-------------|-------|
| Design, código, arte, áudio, publicação | **Dev (R/A)** | — |
| Especificação (GDD) | Dev (R/A) | GDD Architect (C) |
| QA/playtest | Dev + 5 voluntários 14–16 | — |

## 21.2 Milestones e critérios de saída

| # | Milestone | Conteúdo | Critério de saída | Status |
|---|-----------|----------|-------------------|--------|
| M0 | Protótipo | MEC-001–004 + 1 arena, placeholders | 60 FPS; pulo variável OK; input < 100 ms | ⬜ |
| M1 | Vertical Slice | LVL-01 completa + HUD + tutorial | loop 5 min divertido p/ 3/5 testers; tutorial ≤ 90 s | ⬜ |
| M2 | Alpha (MVP) | + LVL-02, loja, Karen, telas React, save, config, áudio placeholder | fluxo Dia 1 ponta a ponta sem crash; E2E verde | ⬜ |
| M3 | Beta | Assets finais, BGM/SFX, a11y, i18n-keys | auditoria + QA sem bugs críticos; 5 playtests | ⬜ |
| M4 | Release | página itch.io, build prod, privacidade | checklist 100%; crash-free ≥ 99% em 50 sessões | ⬜ |

## 21.3 Backlog (MoSCoW) — status ao vivo

Estimativa em **dias ideais** (6 h focadas). Must total ≈ **44 dias**; com buffer de +30% ≈ **57 dias** (~7 meses a 8 h/semana).

| ID | História | Pri. | Est. | Dep. | Status |
|----|----------|------|------|------|--------|
| BKL-001 | Setup Vite+React+TS+Phaser+Tailwind+Zustand | Must | 1 | — | ⬜ |
| BKL-002 | Player: mover/pular (coyote+buffer) | Must | 2 | 001 | ⬜ |
| BKL-003 | Player: soco/chute/hit-stop/dano + FSM | Must | 2 | 002 | ⬜ |
| BKL-004 | `core/`: combos, dinheiro, resgate + Vitest | Must | 2 | 001 | ⬜ |
| BKL-005 | Tilemap Tiled + colisões + câmera | Must | 2 | 002 | ⬜ |
| BKL-006 | HUD React + EventBus (throttle) | Must | 2 | 001 | ⬜ |
| BKL-007 | LVL-01 pedidos + paciência + agressivos | Must | 4 | 003,004,006 | ⬜ |
| BKL-008 | Tutorial embutido LVL-01 (≤90 s, pulável) | Must | 2 | 007 | ⬜ |
| BKL-009 | LVL-02 resgate + fogo + timer + saída | Must | 4 | 003,005 | ⬜ |
| BKL-010 | Karen FSM 2 fases + arena + telegraphs | Must | 4 | 003,005 | ⬜ |
| BKL-011 | Loja React entre empregos | Must | 2 | 006 | ⬜ |
| BKL-012 | Telas: menu/briefing/pausa/derrota/resultado/config | Must | 3 | 006 | ⬜ |
| BKL-013 | Save/load local + migração + retry <3 s | Must | 2 | 012 | ⬜ |
| BKL-014 | Áudio: sprite SFX + BGM + ducking + desbloqueio | Must | 2 | 001 | ⬜ |
| BKL-015 | Acessibilidade MVP (remap, a11y, daltônico) | Must | 2 | 012 | ⬜ |
| BKL-016 | i18n-keys PT-BR + formatos | Must | 1 | 012 | ⬜ |
| BKL-017 | QA: E2E Playwright + matriz de navegadores | Must | 2 | 013 | ⬜ |
| BKL-018 | Assets finais Dia 1 (AST-001–011) | Must | 6 | paralelo | ⬜ |
| BKL-019 | SFX/BGM finais autorais | Must | 5 | 014 | ⬜ |
| BKL-020 | Página itch.io + build prod + privacidade | Must | 1 | 017 | ⬜ |
| BKL-021 | Dias 2–7 + juros + finais | Should | 12 | 020 | ⬜ pós-MVP |
| BKL-022 | Gamepad + conquistas + endless | Could | 6 | 020 | ⬜ pós-MVP |

## 21.4 Cronograma de referência (semanas relativas)

```mermaid
gantt
    title Roadmap MVP (referência, sem prazo fixo)
    dateFormat X
    axisFormat S%q
    section M0 Protótipo
    Setup + player + arena :0, 2
    section M1 Vertical Slice
    LVL-01 + HUD + tutorial :2, 4
    section M2 Alpha MVP
    LVL-02 + Karen + loja + telas + save :4, 8
    section M3 Beta
    Arte e áudio finais + a11y :8, 12
    section M4 Release
    Página itch.io + QA final :12, 13
```

## 21.5 Definition of Ready / Done

- **DoR (iniciar BKL):** REQ ligado + aceite Dado/Quando/Então + placeholders disponíveis + sem dependência aberta.
- **DoD (fechar BKL):** tipos sem erro + testes verdes + 60 FPS + textos via i18n + sem `console.log` + playtest rápido do autor + doc atualizada.

## 21.6 Rotina de controle

| Ritual | Frequência | Saída |
|--------|-----------|-------|
| Revisão do backlog (30 min) | semanal | status atualizado nesta tabela |
| Playtest rápido do autor | a cada BKL fechado | nota no PR |
| Playtests com jovens | M1, M2, M3 (5 pessoas) | [Plano de QA §5](22-plano-de-qa.md) |
| Calibragem de estimativas | após M0 | ajustar dias ideais reais |
