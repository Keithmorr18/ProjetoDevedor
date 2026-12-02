> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §7.17](07-arquitetura-tecnica.md) e [§12](12-premissas-riscos-perguntas.md)

# 24. Log de Decisões (ADR)

> **Objetivo:** registro único de decisões de projeto. Formato: **Contexto → Decisão → Alternativas → Status**. Toda mudança de `[SUPOSIÇÃO]` para `[DECIDIDO]` entra aqui com data.

## 24.1 Decisões arquiteturais (ADR-01 … ADR-07) — `[DECIDIDO]`

| ADR | Decisão | Motivo | Alternativa descartada | Status |
|-----|---------|--------|------------------------|--------|
| ADR-01 | UI complexa em React; mundo em Phaser | acessibilidade, produtividade solo | tudo no canvas | ✅ decidido |
| ADR-02 | Arcade Physics | suficiente, rápida, debugável | Matter.js (overkill) | ✅ decidido |
| ADR-03 | Zustand | leve, pouca cerimônia | Redux Toolkit (verboso) | ✅ decidido |
| ADR-04 | itch.io HTML5 pago; Electron pós-MVP | concilia "download pago" com stack web | Steam direto; .exe nativo | ⏳ **pendente de confirmação (D1)** |
| ADR-05 | GameScene única por `levelId` | evita triplicar código | 3 cenas separadas | ✅ decidido |
| ADR-06 | Regras em `core/` puro | testável sem Phaser | regras dentro das cenas | ✅ decidido |
| ADR-07 | HUD React ≤10 Hz | acessibilidade + clareza | HUD no canvas | ✅ decidido |

## 24.2 Decisões de escopo abertas (sessão de decisão)

> Sessão iniciada em 2026-11-11 — **aguardando o autor**. Atualizar `Status` e refletir nos capítulos do GDD ao decidir.

### D1 — Distribuição e plataforma (§12 item 10) · ⏳ em aberto

- **Contexto:** ADR-04 prevê itch.io HTML5 pago no MVP, Electron pós-MVP. GDD marca `[SUPOSIÇÃO]`.
- **Opções:**
  - **a)** Aprovar ADR-04 como está (HTML5 pago; Electron Could) — *recomendado: custo 0, atualização instantânea*
  - **b)** HTML5 + Electron já no MVP (gera `.exe`, +1–2 dias de packaging)
  - **c)** HTML5 agora + Electron obrigatório no pós-MVP
  - **d)** `.exe` desde o início (Electron já no MVP como prioridade)
- **Decisão:** _a preencher_
- **Data:** _

### D2 — Ordem fixa dos empregos (§12 item 8) · ⏳ em aberto

- **Contexto:** MVP fixa Lanchonete → Loja → Bombeiro → Loja → Karen.
- **Opções:** **a)** manter ordem fixa (reduz escopo) · **b)** permitir escolha Lanchonete/Bombeiro (2 ramificações)
- **Decisão:** _a preencher_

### D3 — Curva de pedidos (§12 item 6) · ⏳ em aberto

- **Contexto:** pedidos 2→4 itens, máx. 2 clientes simultâneos, paciência 25 s [SUPOSIÇÃO].
- **Opções:** **a)** manter curva e validar no playtest M1 · **b)** começar com 1–2 itens por mais tempo (mais fácil) · **c)** 3 clientes desde o 2º minuto (mais tenso)
- **Decisão:** _a preencher_

### D4 — Classificação indicativa (§12 item 1) · ⏳ em aberto

- **Contexto:** 12 anos (ClassInd) proposto; violência cartunesca, tema de dívida sem apologia.
- **Opções:** **a)** manter 12 e reavaliar no Beta · **b)** antecipar avaliação com conteúdo parcial em M2
- **Decisão:** _a preencher_

## 24.3 Outras pendências do §12 (referência)

| # | Pendência | Dono | Quando | Status |
|---|-----------|------|--------|--------|
| 3 | Retry mantém R$ ganho | Dev | M1 | ⏳ |
| 4 | Derrota Bombeiro: tempo OU vítima | Dev | M2 | ⏳ |
| 5 | Resgate R$ 100 + bônus R$ 50 | Dev | M2 | ⏳ |
| 7 | Teclas alt. U/I para combos | Dev | M1 | ⏳ |
| 9 | Dívida R$ 3.500 / meta Dia 1 R$ 600 / preço R$ 19,90 | Dev | M2 | ⏳ |
| 11 | Nome "Seu Cobra" e NPCs | Dev | M3 | ⏳ |
| 15 | **Nome final do jogo** (provisório "Projeto Devedor") | Dev | M3 | ⏳ |

## 24.4 Como registrar uma decisão

1. Abrir issue com tag `decisão` (ou discutir com o autor).
2. Preencher contexto/opções/decisão/data nesta página.
3. Propagar `[DECIDIDO]` nos capítulos do GDD afetados.
4. Se mexer em escopo: atualizar MoSCoW (GDD §1.9) e backlog (§21).
