> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 13. Apêndices

### A. Glossário

| Termo | Definição |
|-------|-----------|
| GDD | Game Design Document — este documento |
| Core loop | Ciclo repetitivo central do jogo (§2.1) |
| MVP | Menor versão jogável que valida a ideia (aqui: Dia 1) |
| Vertical Slice | Fatia polida (aqui: LVL-01 completo) |
| MoSCoW | Must / Should / Could / Won't |
| FSM | Máquina de estados finitos |
| ADR | Registro de decisão arquitetural |
| Juice | Feedback sensorial (tela treme, sons, partículas) |
| Object pooling | Reuso de objetos p/ performance |
| Atlas | Imagem única com vários sprites |
| Coyote time | Pular logo após sair da plataforma (100 ms) |
| TTI | Tempo até o jogo responder ao jogador |
| Karen | Chefona do Dia 1; arquétipo cômico da cliente exigente |
| DIA DO PAGAMENTO | Clímax do jogo completo (fim do Dia 7) |

### B. Referências e inspirações

- Phaser Docs / Exemplos — https://docs.phaser.io · https://phaser.io/examples
- Template Phaser + React TS — https://github.com/phaserjs/template-react-ts
- Game Programming Patterns (Nystrom) — https://gameprogrammingpatterns.com
- Game Accessibility Guidelines — https://gameaccessibilityguidelines.com
- WCAG 2.2 — https://www.w3.org/TR/WCAG22/
- ClassInd — https://www.gov.br/mj/pt-br/assuntos/seus-direitos/classificacao
- LGPD — Lei nº 13.709/2018

### C. Créditos e licenças de terceiros

| Item | Licença prevista | Status |
|------|------------------|--------|
| React, Vite, TypeScript, Zustand, Tailwind | MIT | [DECIDIDO] |
| Phaser 3 | MIT | [DECIDIDO] |
| Tiled, free-tex-packer, Vitest, Playwright, Testing Library | GPL/MIT/BSD (ferramentas) | [DECIDIDO] |
| Fontes pixel (ex.: Press Start 2P / VT323) | SIL OFL | [SUPOSIÇÃO] — confirmar arquivos |
| Arte/áudio do jogo | 100% autorais, sem IA | [DECIDIDO] — © do autor |
| Nenhum asset de terceiros sem licença | — | Verificar antes do Release |

### D. Relatório de Auditoria do GDD (checklist ✔/✖)

Executada na Fase 6 (auto-revisão):

**Completude**
- ✔ Todas as 13 seções presentes e preenchidas (N/A justificados: touch, backend, telemetria, PWA, anúncios).
- ✔ Elevator pitch ≤ 50 palavras (48) e 4 pilares definidos.
- ✔ Core loop em 3 camadas com diagrama.
- ✔ Vitória/derrota/retry por emprego + jogo completo definidos.
- ✔ Fluxo de telas completo (loading, pausa, config, erro, créditos).

**Consistência**
- ✔ IDs únicos (MEC/ENT/LVL/ITM/UI/AST/SFX/BGM/EVT/REQ/BKL/RSK/ADR/TST) e referências cruzadas válidas.
- ✔ Números coerentes (HP 100, Karen 300, dívida R$ 3.500, timers 180 s em todas as seções).
- ✔ Nenhuma mecânica contradiz pilares (tudo reforça "trampo é luta" + humor + prazo).
- ✔ MVP (44 dias ideais) compatível com equipe solo sem prazo + buffer 30%.

**Técnica (React + Phaser)**
- ✔ Separação React × Phaser + contrato de eventos tipado (§7.5).
- ✔ Ciclo de vida Phaser.Game tratado (monta/desmonta, unsub, StrictMode).
- ✔ Orçamento de performance + plano de assets (atlas, sprite de áudio, pacote Dia 1).
- ✔ Escala (FIT 720p), input remapeável, save local versionado.
- ✔ Testes (unit/integração/E2E/playtest) + deploy itch.io + CI definidos.

**Conformidade e inclusão**
- ✔ Classificação 12 [SUPOSIÇÃO] justificada; privacidade (zero coleta); licenças OFL/MIT; acessibilidade §4.6.
- ✔ Monetização paga única, sem dark patterns, sem ads/IAP.

**Produção**
- ✔ Roadmap M0–M4 com critérios de saída.
- ✔ Backlog MoSCoW (22 itens) com estimativas e dependências.
- ✔ 8 riscos com P×I, mitigação e dono.
- ✔ Suposições/pendências consolidadas na Seção 12.

**Resultado: 22/22 ✔ — GDD aprovado para entrega como v0.1.0 (Rascunho).**
