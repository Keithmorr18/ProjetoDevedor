> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §10](10-qualidade-testes-lancamento.md)

# 22. Plano de QA

> **Objetivo:** garantir qualidade do MVP Dia 1. Combine testes automatizados (Vitest/Playwright), QA manual por milestone e playtests com o público-alvo. **Marque os casos conforme passam.**

## 22.1 Estratégia por camada

| Camada | Ferramenta | Alvo | Gate |
|--------|-----------|------|------|
| Unitário | Vitest | `core/` (combos, resgate, dinheiro, dívida, timers), FSMs puras | PR |
| Componente | Testing Library | Loja, HUD, remapeamento | PR |
| E2E | Playwright | Menu→LVL-01→Loja→LVL-02→Karen→Resultado; pausa/retry; save | PR (M2+) |
| Manual | checklist §22.3 | todas as MECs | milestone |
| Debug | `?debug=1` | FPS, hitboxes, cheats, seed | sempre |
| Playtest | §22.4 | 5 jovens 14–16 | M1/M2/M3 |

## 22.2 Matriz de navegadores (desktop 1280×720+, teclado)

| Navegador | Versão mín. | Prioridade | Status |
|-----------|-------------|-----------|--------|
| Chrome | última −1 | Obrigatório | ⬜ |
| Edge | última −1 | Obrigatório | ⬜ |
| Firefox | última −1 | Obrigatório | ⬜ |
| Safari (macOS) | 16+ | Best-effort (áudio M4A) | ⬜ |
| Opera/Brave | — | Smoke test | ⬜ |

**Critérios de aceite:** crash-free ≥ 99% (50 sessões) · nenhum bug crítico · FPS ≥ 55 médio.

## 22.3 Casos de teste críticos (Dado/Quando/Então)

| TST | Caso | MEC | Status |
|-----|------|-----|--------|
| TST-001 | Dado no chão, Quando segura D 1 s, Então desloca 260 px ±5% e anima `run` | MEC-001 | ⬜ |
| TST-002 | Dado na borda, Quando pula ≤100 ms após sair, Então pula (coyote 100 ms; buffer 120 ms) | MEC-004 | ⬜ |
| TST-003 | Dado inimigo a 40 px, Quando soca, Então HP −8, hit-stop 40 ms, SFX-001, cooldown 280 ms | MEC-002 | ⬜ |
| TST-004 | Dado pedido [pão,salada], Quando soco→upper no balcão, Então conclui, +R$ 15–25, SFX-006 | MEC-005 | ⬜ |
| TST-005 | Dado cliente 25 s sem entrega, Quando timer zera, Então vira agressivo (telegraph 600 ms) | MEC-006 | ⬜ |
| TST-006 | Dado vítima na saída, Quando aperta E, Então salva +R$ 100, contador 1/3, SFX-010 | MEC-007 | ⬜ |
| TST-007 | Dado Karen em 50% HP, Quando atingida, Então fase 2 (+investida, +30% vel.) e barra atualiza | MEC-011 | ⬜ |
| TST-008 | Dado pausado, Quando retoma, Então timers/física exatos; retry < 3 s mantém R$ | MEC-012 | ⬜ |
| TST-009 | Dado saldo R$ 100, Quando compra R$ 60, Então saldo R$ 40; sem saldo bloqueia | MEC-010 | ⬜ |
| TST-010 | E2E: fluxo Dia 1 completo sem erro de console | fluxo | ⬜ |

## 22.4 Protocolo de playtest

| Campo | Definição |
|-------|-----------|
| Perfil | 5 jovens 14–16, experiência moderada, nunca jogaram; **consentimento dos responsáveis**; 30 min cada |
| Roteiro | 1) tutorial sem ajuda (observar) → 2) LVL-01 completo → 3) loja → 4) LVL-02 3 min → 5) questionário |

**Métricas e metas:**

| Métrica | Meta |
|---------|------|
| Concluiu tutorial | ≥ 85% |
| Concluiu Dia 1 (1ª sessão) | ≥ 60% |
| Diversão (1–5) | ≥ 4,0 |
| Entendeu a dívida? | sim/não (meta: todos) |

**Perguntas do questionário:**
1. O que é pão/salada/hambúrguer/tomate no controle?
2. O que te matou e por quê?
3. O que compraria na loja?
4. Pagaria R$ 19,90? Por quê?

## 22.5 KPIs do produto

| KPI | Meta | Como medir |
|-----|------|-----------|
| Crash-free | ≥ 99% (50 sessões) | checklist QA |
| FPS médio | ≥ 55 | overlay `?debug=1` |
| Tempo de sessão Dia 1 | 15–25 min | cronômetro playtest |
| Conversão página→compra (pós-lanç.) | ≥ 2% | analytics itch.io |
| Avaliação itch.io | ≥ 4/5 | reviews |
