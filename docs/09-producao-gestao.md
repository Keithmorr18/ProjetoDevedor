> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 9. Produção e Gestão

### 9.1 Equipe, papéis e responsabilidades (RACI simplificado)

Equipe: **1 pessoa** (programação + game design + arte + áudio). RACI simplificado:

| Área | Responsável | Apoio | Notas |
|------|-------------|-------|-------|
| Design/código | Dev (R/A) | GDD Architect (C) | Este GDD é a spec |
| Arte/animação | Dev (R/A) | — | Placeholders primeiro (risco §9.6) |
| Áudio | Dev (R/A) | — | Bips provisórios até Alpha |
| QA/playtest | Dev + 5 voluntários 14–16 (C/I) | — | Roteiro §10.3 |
| Publicação | Dev (R/A) | — | itch.io |

### 9.2 Roadmap por milestones (Protótipo → Vertical Slice → Alpha → Beta → Release) com critérios de saída

Sem prazo fixo por decisão do autor; usar **esforço relativo**. Referência [SUPOSIÇÃO]: 8 h/semana → 1 milestone ≈ 2–4 semanas. Ordem:

| Milestone | Conteúdo | Critério de saída (DoD do milestone) |
|-----------|----------|--------------------------------------|
| M0 Protótipo (MEC-001–004 + 1 arena) | Andar/pular/soco/chute com placeholders; 1 inimigo dummy | Jogável 60 FPS; pulo variável OK; input < 100 ms |
| M1 Vertical Slice (LVL-01 jogável) | Lanchonete completa: pedidos, paciência, agressivos, timer, HUD, derrota/retry | Loop 5 min divertido p/ 3/5 playtesters; tutorial ≤ 90 s |
| M2 Alpha = MVP funcional | + LVL-02, loja, Karen, telas React, save, config, áudio placeholder | Fluxo Dia 1 de ponta a ponta sem crash; E2E verde |
| M3 Beta (arte/áudio finais) | Assets finais AST-001–011, BGM/SFX finais, acessibilidade, i18n-keys | Auditoria §13 + QA §10.1 sem bugs críticos; 5 playtests |
| M4 Release (itch.io pago) | Página, preço, trailer/GIFs, política de privacidade, build prod | Checklist §10.5 100%; crash-free ≥ 99% em 50 sessões |

### 9.3 Backlog inicial priorizado (tabela: ID, história, requisito, prioridade MoSCoW, estimativa, dependência, DoD)

Estimativa em **dias ideais** (6 h focadas) [SUPOSIÇÃO p/ iniciante, com folga]. Total Must ≈ 44 dias ideais.

| ID | História (como/quero/para) | REQ | Pri. | Est. | Dep. | DoD |
|----|----------------------------|-----|------|------|------|-----|
| BKL-001 | Setup Vite+React+TS+Phaser+Tailwind+Zustand | REQ-NF-001 | Must | 1 | — | `npm run dev/build/test` verdes; PhaserGame monta/desmonta sem duplicar canvas |
| BKL-002 | Player: mover/pular (coyote+buffer) | REQ-F-001 | Must | 2 | 001 | TST-001/002 passam; 60 FPS |
| BKL-003 | Player: soco/chute/hit-stop/dano + FSM | REQ-F-002 | Must | 2 | 002 | TST-003 passa; feedback < 100 ms |
| BKL-004 | `core/`: combos, dinheiro, resgate + Vitest | REQ-F-003/004/005 | Must | 2 | 001 | Cobertura ≥ 80% em `core/` |
| BKL-005 | Tilemap Tiled + colisões + câmera follow | REQ-F-006 | Must | 2 | 002 | LVL carrega do .tmj; bounds OK |
| BKL-006 | HUD React + EventBus (throttle) | REQ-F-007 | Must | 2 | 001 | ≤10 Hz; sem re-render por frame |
| BKL-007 | LVL-01 pedidos + paciência + agressivos | REQ-F-003 | Must | 4 | 003,004,006 | TST-004/005 passam; 2 clientes máx. |
| BKL-008 | Tutorial embutido LVL-01 (≤90 s, pulável) | REQ-F-008 | Must | 2 | 007 | 4/5 testers concluem sem ajuda |
| BKL-009 | LVL-02 resgate + fogo + timer + saída | REQ-F-004 | Must | 4 | 003,005 | TST-006 passa; 3 vítimas |
| BKL-010 | Karen FSM 2 fases + arena + telegraphs | REQ-F-009 | Must | 4 | 003,005 | TST-007 passa; barra de boss |
| BKL-011 | Loja React entre empregos | REQ-F-005 | Must | 2 | 006 | Compra debita; sem dinheiro bloqueia |
| BKL-012 | Telas: menu/briefing/pausa/derrota/resultado/créditos/config | REQ-F-010 | Must | 3 | 006 | Fluxo §4.1 navegável |
| BKL-013 | Save/load local + migração + retry <3 s | REQ-F-011 | Must | 2 | 012 | Reload mantém progresso; save corrompido não quebra |
| BKL-014 | Áudio: sprite SFX + BGM + ducking + desbloqueio | REQ-F-012 | Must | 2 | 001 | Nenhum áudio antes do gesto; volumes persistem |
| BKL-015 | Acessibilidade MVP (remap, reduced motion, daltônico, fonte grande) | REQ-NF-004 | Must | 2 | 012 | Checklist §4.6 manual OK |
| BKL-016 | i18n-keys PT-BR + formatos | REQ-NF-005 | Must | 1 | 012 | Zero string hard-coded na UI |
| BKL-017 | QA: E2E Playwright + matriz navegadores | REQ-NF-002 | Must | 2 | 013 | E2E verde; Chrome/FF/Edge OK (Safari best-effort) |
| BKL-018 | Assets finais Dia 1 (AST-001–011) | REQ-F-013 | Must | 6 | — (paralelo) | Atlas < 6 MB; anims nos FPS §5.3 |
| BKL-019 | SFX/BGM finais autorais | REQ-F-012 | Must | 5 | 014 | Tabela §6.2 completa OGG+M4A |
| BKL-020 | Página itch.io + build prod + privacidade | REQ-NF-006 | Must | 1 | 017 | Checklist §10.5 OK |
| BKL-021 | Dias 2–7 + juros + finais (Should) | REQ-F-014 | Should | 12 | 020 | — (pós-MVP) |
| BKL-022 | Gamepad + conquistas + endless (Could) | — | Could | 6 | 020 | — (pós-MVP) |

Buffer recomendado: +30% (M0–M4) p/ polimento/bugs → ~57 dias ideais ≈ 7 meses a 8 h/semana [SUPOSIÇÃO].

### 9.4 Cronograma (Mermaid Gantt)

Semanas relativas (S1 = início), referência a 8 h/semana [SUPOSIÇÃO]:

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

### 9.5 Definition of Ready / Definition of Done

- **DoR (p/ iniciar BKL):** REQ ligado + aceite Dado/Quando/Então + assets placeholder disponíveis + sem dependência aberta.
- **DoD (p/ fechar BKL):** código + tipos sem erro + testes ligados verdes + 60 FPS sem regressão + texto via i18n-keys + sem `console.log` + playtest rápido do autor + doc atualizada se mudou parâmetro.

### 9.6 Gestão de riscos (prob × impacto × mitigação × dono)

P = probabilidade (1–5), I = impacto (1–5). E = P×I.

| ID | Risco | P | I | E | Mitigação | Dono |
|----|-------|---|---|---|-----------|------|
| RSK-01 | Assets 100% autorais sobrecarregam solo dev | 5 | 5 | 25 | Placeholders até Alpha; Vertical Slice primeiro; atlas reaproveitável; cortar AST-012 p/ rascunho | Dev |
| RSK-02 | 2 empregos muito distintos viram "2 jogos" | 4 | 5 | 20 | GameScene parametrizada (ADR-05); base compartilhada; diferenças só em `systems/`+dados | Dev |
| RSK-03 | Sem prazo → escopo cresce / projeto para | 4 | 4 | 16 | Travar MVP (§1.9 Must); milestones por esforço; revisão semanal de 30 min | Dev |
| RSK-04 | Iniciante + Phaser: bugs de ciclo de vida/listener | 4 | 3 | 12 | Template PhaserGame + checklist unsub; `?debug=1`; E2E cedo | Dev |
| RSK-05 | Combos (W+J, S+K no ar) frustram público casual | 3 | 4 | 12 | Tutorial gradual; teclas alternativas únicas (U/I); pedidos começam com 2 itens | Dev |
| RSK-06 | Economia desbalanceada (dívida impossível/fácil) | 3 | 4 | 12 | Parâmetros em JSON; meta parcial Dia 1; 5 playtests com telemetry manual de R$ | Dev |
| RSK-07 | Áudio autoral atrasa Beta | 4 | 3 | 12 | Placeholders até Alpha; priorizar SFX de feedback; BGMs simples em loop | Dev |
| RSK-08 | Tema agiotagem sensível p/ 14–16 | 2 | 5 | 10 | Cobra como vilão; sem apologia; classificação 12; texto revisado por adulto | Dev |

### 9.7 Orçamento e custos (se aplicável)

Custo direto ≈ R$ 0 (ferramentas gratuitas: Vite, Phaser, Tiled, free-tex-packer; itch.io sem taxa inicial — rev share configurável). Custos opcionais: domínio, Aseprite (pago, ou trial/versão gratuita), DAW/plugins. Tempo é o custo principal (~57 dias ideais + 30% buffer).
