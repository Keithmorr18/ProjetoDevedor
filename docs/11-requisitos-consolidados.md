> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 11. Requisitos Consolidados

### 11.1 Requisitos funcionais (REQ-F-###)

| ID | Requisito | MECEntidade | Prioridade |
|----|-----------|-------------|------------|
| REQ-F-001 | Movimentar e pular com física consistente (coyote + buffer) | MEC-001/004 | Must |
| REQ-F-002 | Socar/chutar/upper/voadora com dano, cooldown e feedback < 100 ms | MEC-002/003 | Must |
| REQ-F-003 | Lanchonete: pedidos por combos, paciência, clientes agressivos, timer 180 s | MEC-005/006/009, LVL-01 | Must |
| REQ-F-004 | Bombeiro: carregar/salvar, HP de NPCs, fogo, timer 180 s, saída | MEC-007/008/009, LVL-02 | Must |
| REQ-F-005 | Loja entre empregos com 4 itens e débito de saldo | MEC-010 | Must |
| REQ-F-006 | Fases via Tiled com colisões, câmera follow e bounds | LVL-01–03 | Must |
| REQ-F-007 | HUD (HP, timer, saldo, objetivo, pedidos, boss) via EventBus ≤ 10 Hz | EVT-002–005 | Must |
| REQ-F-008 | Tutorial ≤ 90 s embutido, pulável e acessível em "Como jogar" | MEC-001–005 | Must |
| REQ-F-009 | Boss Karen 2 fases com telegraphs de 600 ms e barra | MEC-011, LVL-03 | Must |
| REQ-F-010 | Telas React: menu, briefing, pausa, derrota, loja, resultado, config, créditos, intro | UI-01–11 | Must |
| REQ-F-011 | Save local com versão/migração; retry < 3 s mantendo R$ ganho | MEC-012 | Must |
| REQ-F-012 | SFX sprite + 5 BGMs + ducking + desbloqueio por gesto + volumes persistidos | SFX/BGM | Must |
| REQ-F-013 | Assets visuais do Dia 1 (AST-001–011) em atlas ≤ 6 MB | AST | Must |
| REQ-F-014 | (Should) Dias 2–7, juros, finais múltiplos | Meta | Should |

### 11.2 Requisitos não funcionais (REQ-NF-###): desempenho, compatibilidade, acessibilidade, segurança

| ID | Requisito | Meta |
|----|-----------|------|
| REQ-NF-001 | Stack TS strict + Vite + React + Phaser; CI lint+tipos+testes+build | Build verde; zero `any` em eventos/entidades |
| REQ-NF-002 | Compatibilidade desktop | Chrome/Edge/FF obrigatórios; Safari best-effort; 1280×720 FIT |
| REQ-NF-003 | Desempenho | 60 FPS; TTI < 3 s; bundle < 500 KB gzip (s/ Phaser); assets < 10 MB; < 100 draw calls |
| REQ-NF-004 | Acessibilidade | §4.6: remap, daltônico, reduced motion, fonte grande, contraste ≥ 4,5:1, sem cor/som exclusivos |
| REQ-NF-005 | i18n | 100% textos via chaves PT-BR; moeda/data via Intl |
| REQ-NF-006 | Segurança/privacidade | Zero coleta; save local; CSP; sem anúncios/IAP; aviso foto; classificação 12 [SUPOSIÇÃO] |
| REQ-NF-007 | Testabilidade | `core/` ≥ 80% cobertura; E2E fluxo Dia 1; `?debug=1` com FPS/hitbox/cheats |

### 11.3 Matriz de rastreabilidade (Mecânica ↔ Requisito ↔ Tarefa ↔ Teste)

| MEC | REQ | BKL | TST |
|-----|-----|-----|-----|
| MEC-001/004 | REQ-F-001 | BKL-002/005 | TST-001/002 |
| MEC-002/003 | REQ-F-002 | BKL-003 | TST-003 |
| MEC-005/006 | REQ-F-003 | BKL-004/007/008 | TST-004/005 |
| MEC-007/008 | REQ-F-004 | BKL-009 | TST-006 |
| MEC-009 | REQ-F-003/004 | BKL-007/009 | TST-004/006 |
| MEC-010 | REQ-F-005 | BKL-011 | TST-009 |
| MEC-011 | REQ-F-009 | BKL-010 | TST-007 |
| MEC-012 | REQ-F-011 | BKL-012/013 | TST-008 |
| HUD/EventBus | REQ-F-007 | BKL-006 | TST-010 |
| Áudio | REQ-F-012 | BKL-014/019 | Manual |
| Acess./i18n | REQ-NF-004/005 | BKL-015/016 | Manual |
