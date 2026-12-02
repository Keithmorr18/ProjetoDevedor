> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 10. Qualidade, Testes e Lançamento

### 10.1 Plano de QA e matriz de dispositivos/navegadores

- QA manual por milestone (checklist §10.2) + E2E automatizado + 5 playtests (Beta).
- Matriz MVP (desktop 1280×720+, teclado):

| Navegador | Versão mín. [SUPOSIÇÃO] | Status |
|-----------|--------------------------|--------|
| Chrome | última −1 | Obrigatório |
| Edge | última −1 | Obrigatório |
| Firefox | última −1 | Obrigatório |
| Safari (macOS) | 16+ | Best-effort (testar áudio M4A) |
| Opera/Brave | — | Smoke test único |

Critérios: crash-free ≥ 99% (50 sessões), nenhum bug crítico (trava, save perdido, áudio antes do gesto), FPS ≥ 55 médio.

### 10.2 Casos de teste críticos e critérios de aceite por mecânica

| TST | Caso (Dado/Quando/Então) | MEC |
|-----|--------------------------|-----|
| TST-001 | Dado no chão, Quando segura D 1 s, Então desloca 260 px ±5% e animação run toca | MEC-001 |
| TST-002 | Dado na borda, Quando anda p/ fora e pula em ≤100 ms, Então pula (coyote); buffer 120 ms aceita pulo antecipado | MEC-004 |
| TST-003 | Dado inimigo a 40 px, Quando soca, Então HP −8, hit-stop 40 ms, SFX-001, cooldown 280 ms respeitado | MEC-002 |
| TST-004 | Dado pedido [pão,salada], Quando soco→upper no balcão, Então pedido conclui, saldo +R$ 15–25, SFX-006 | MEC-005 |
| TST-005 | Dado cliente há 25 s sem entrega, Quando timer zera, Então vira agressivo com telegraph 600 ms e ataca | MEC-006 |
| TST-006 | Dado segurando vítima na saída, Quando aperta E, Então salva +R$ 100, contador 1/3, SFX-010 | MEC-007 |
| TST-007 | Dado Karen em 50% HP, Quando atingida, Então fase 2 ativa (investida +30% vel.), barra atualiza | MEC-011 |
| TST-008 | Dado pausado, Quando retoma, Então timers/física continuam exatos; retry < 3 s mantém R$ ganho | MEC-012 |
| TST-009 | Dado saldo R$ 100, Quando compra R$ 60, Então saldo R$ 40 e efeito aplica; sem saldo bloqueia | MEC-010 |
| TST-010 | E2E: Menu→LVL-01→Loja→LVL-02→Karen→Resultado sem erro de console | Fluxo |

### 10.3 Plano de playtest (perfil, roteiro, métricas, perguntas)

- Perfil: 5 jovens 14–16, experiência moderada, nunca jogaram; consentimento dos responsáveis; 30 min cada.
- Roteiro: (1) jogar tutorial sem ajuda (observar); (2) LVL-01 completo; (3) loja; (4) LVL-02 3 min; (5) questionário.
- Métricas: concluiu tutorial? (meta ≥ 85%), tempo p/ 1º pedido, mortes por emprego, R$ ao fim do Dia 1, diversão 1–5 (meta ≥ 4), entendeu a dívida? (sim/não).
- Perguntas: "O que é pão/salada/hambúrguer/tomate no controle?" / "O que te matou e por quê?" / "O que compraria na loja?" / "Pagaria R$ 19,90? Por quê?".

### 10.4 KPIs e métricas de sucesso (retenção D1/D7/D30, tempo de sessão, taxa de conclusão, crash rate)

Jogo pago single-player (sem telemetria no MVP — medir via playtests + página itch.io):

| KPI | Meta MVP [SUPOSIÇÃO] | Como medir |
|-----|----------------------|------------|
| Conclusão do tutorial | ≥ 85% | Playtest observado |
| Conclusão do Dia 1 (1ª sessão) | ≥ 60% | Playtest |
| Tempo de sessão | 15–25 min (Dia 1) | Cronômetro playtest |
| Diversão (1–5) | ≥ 4,0 | Questionário |
| Crash-free | ≥ 99% (50 sessões QA) | Checklist |
| FPS médio | ≥ 55 | Overlay debug |
| Conversão página→compra (pós-lanç.) | ≥ 2% | Analytics do itch.io |
| Avaliação itch.io | ≥ 4/5 | Reviews |

### 10.5 Checklist de lançamento (legal, loja/plataforma, SEO/OG tags, termos, política de privacidade)

- [ ] Build prod testado do zero (cache limpo) nos 4 navegadores.
- [ ] Página itch.io: título, capa 630×500, 5+ GIFs/screenshots, descrição PT-BR, preço R$ 19,90 [SUPOSIÇÃO], classificação 12, aviso fotossensibilidade.
- [ ] OG tags + favicon + título/descrição; `index.html` com CSP e sem rastreadores.
- [ ] Política de privacidade ("não coletamos dados") + créditos/licenças (fontes OFL, libs MIT).
- [ ] Termos simples de uso; reembolso via itch.io; contato de suporte.
- [ ] Trailer ≤ 60 s (Could) ou GIF de gameplay no topo.
- [ ] Changelog v1.0.0; tag git; backup do `dist/` + saves de teste limpos.
- [ ] Pesquisa de similaridade do nome "Projeto Devedor" (título provisório — buscar antes de lançar).
