> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §9.6](09-producao-gestao.md)

# 25. Registro de Riscos

> **Objetivo:** monitorar riscos vivos do projeto. **E = P × I** (1–5 cada). Revisar semanalmente (rotina em [Plano de Produção §21.6](21-plano-de-producao.md)).

## 25.1 Quadro de riscos

| ID | Risco | P | I | **E** | Mitigação | Dono | Status |
|----|-------|---|---|-------|-----------|------|--------|
| RSK-01 | Assets 100% autorais sobrecarregam o dev solo | 5 | 5 | **25** | Placeholders até Alpha; Vertical Slice primeiro; atlas reaproveitável; cortar AST-012 p/ rascunho | Dev | 🔴 aberto |
| RSK-02 | 2 empregos distintos viram "2 jogos" | 4 | 5 | **20** | GameScene parametrizada (ADR-05); base compartilhada; diferenças só em `systems/` + dados | Dev | 🔴 aberto |
| RSK-03 | Sem prazo → escopo cresce / projeto para | 4 | 4 | **16** | Travar MVP (GDD §1.9); milestones por esforço; revisão semanal de 30 min | Dev | 🟡 aberto |
| RSK-04 | Iniciante + Phaser: bugs de ciclo de vida/listener | 4 | 3 | **12** | Template PhaserGame + checklist unsub; `?debug=1`; E2E cedo | Dev | 🟡 aberto |
| RSK-05 | Combos (W+J, S+K) frustram público casual | 3 | 4 | **12** | Tutorial gradual; teclas únicas alternativas (U/I); pedidos com 2 itens | Dev | 🟡 aberto |
| RSK-06 | Economia desbalanceada (dívida impossível/fácil) | 3 | 4 | **12** | Parâmetros em JSON; meta parcial Dia 1; 5 playtests medindo R$ | Dev | 🟡 aberto |
| RSK-07 | Áudio autoral atrasa Beta | 4 | 3 | **12** | Placeholders até Alpha; priorizar SFX de feedback; BGMs simples | Dev | 🟡 aberto |
| RSK-08 | Tema agiotagem sensível p/ 14–16 | 2 | 5 | **10** | Cobra como vilão; sem apologia; ClassInd 12; texto revisado | Dev | 🟢 monitorado |

## 25.2 Legenda e regras

- 🔴 E ≥ 20 · 🟡 10 ≤ E ≤ 19 · 🟢 E < 10 (ou já mitigado).
- Revisar **toda semana**: atualizar P/I, trocar status, criar issue para mitigação em andamento.
- Fechar risco quando a mitigação estiver completa (ex.: RSK-01 → após M3 com assets finais).

## 25.3 Riscos do portfólio (watchlist — não planejados)

| Risco | Nota |
|-------|------|
| Nome "Projeto Devedor" colide com marca existente | pesquisa de similaridade antes do M4 (§10.5) |
| itch.io muda política de HTML5 pago | acompanhar comunicação da plataforma |
| Rejeição do público à mecânica "combo = pedido" | playtest M1 é o gate (meta: 3/5 divertido) |
