> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §4](04-interface-ux-ui.md)

# 19. Guia de UX/UI

> **Objetivo:** spec tela a tela para implementação em **React** (menus/HUD) sobre o canvas Phaser. Fluxo completo: Boot → Preload → Menu → Jogo → Pausa → Derrota → Créditos.

## 19.1 Fluxo de telas

```mermaid
flowchart TD
    A[Boot] --> B[Preload]
    B --> C{Primeira vez?}
    C -- Sim --> D[Intro 4 quadrinhos]
    C -- Não --> E[Menu]
    D --> E
    E --> F[Novo Dia 1] --> K[Briefing]
    E --> G[Continuar] --> K
    E --> H[Como jogar]
    E --> I[Config]
    E --> J[Créditos]
    K --> L[Jogo LVL-01/02/03]
    L <--> M[Pausa]
    L --> N[Loja] --> L
    L --> O[Derrota] --> L
    L --> P[Resultado do Dia] --> E
```

## 19.2 Specs por tela

| ID | Tela | Elementos | Estados |
|----|------|-----------|---------|
| UI-01 | Boot/Preload | logo, barra de progresso, dica rotativa, "clique para começar" | carregando / pronto (desbloqueio de áudio) |
| UI-02 | Menu | título, João pixel art, 5 botões, rodapé (versão + dívida flavor) | novo jogo / continuar (desabilitado sem save) |
| UI-03 | Intro | 4 quadros, avançar, botão Pular | quadro 1–4 |
| UI-04 | Briefing | nome do emprego, objetivo (1 linha), controles, "Começar turno" | — |
| UI-05 | Como jogar | abas: Controles / Lanchonete / Bombeiro / Dicas | aba ativa |
| UI-06 | Config | áudio (3 sliders), remapear teclas, qualidade, idioma (PT-BR), a11y | salvo em `pd_settings_v1` |
| UI-07 | Pausa | Retomar / Reiniciar / Como jogar / Sair; mostra objetivo | pausado |
| UI-08 | Loja | saldo, 4 cards (nome, efeito, preço, Comprar), "Próximo emprego" | comprado / sem dinheiro (desabilitado) |
| UI-09 | Resultado | "DIA 1 CONCLUÍDO!", breakdown (lanches/resgates/boss/gastos), total | vitória |
| UI-10 | Derrota | motivo + dica, "Tentar de novo (< 3 s)" / Menu | — |
| UI-11 | Créditos | autor, ferramentas, licenças, "Feito à mão, sem IA nos assets" | — |

## 19.3 HUD (React, overlay)

| Região | Conteúdo |
|--------|----------|
| Topo-esquerda | HP (barra + número) + status ativos (café/luva com timer) |
| Topo-centro | timer MM:SS (pisca nos últimos 10 s) + nome do emprego |
| Topo-direita | saldo do dia (R$) + dívida total (R$ 3.500) + botão ⏸ |
| Mundo (LVL-01) | pedidos na cabeça do cliente (ícones na ordem) + barra de paciência |
| Mundo (LVL-02) | "Salvos X/3" + seta até a saída ao carregar + mini-barras de HP |

Regras: `pointer-events: none` exceto ⏸; atualização ≤ **10 Hz**; layout em % + `clamp()`; legível a 1024×576.

## 19.4 Feedback (juice)

| Ação | Visual | Som |
|------|--------|-----|
| Golpe acerta | hit-stop 40–60 ms + flash + nº de dano + 4 partículas | SFX-001/002 (pitch ±8%) |
| Pedido certo | ícone acende + popup "+R$" | SFX-006 |
| Pedido errado | ícone treme + vermelho | SFX-007 |
| Dano no João | flash vermelho + vinheta + shake 4 px | SFX-003 |
| Salvamento | confete + "SALVO! +R$ 100" | SFX-010 |
| Karen fase 2 | zoom-punch 1,05×/300 ms + shake | SFX-015 |

## 19.5 Acessibilidade (checklist de implementação)

- [ ] Remapeamento de teclas + alternativas únicas (U = uppercut, I = voadora)
- [ ] Pedidos/paciência nunca só por cor (ícone + forma + "2/4")
- [ ] Modo daltônico (verde/vermelho → azul/laranja)
- [ ] Contraste ≥ 4,5:1 · fonte mínima 16 px · opção fonte grande +25%
- [ ] "Reduzir movimento": desliga shake, zoom-punch e flashes
- [ ] ≤ 3 flashes/s · aviso de fotossensibilidade na 1ª execução
- [ ] Áreas de clique ≥ 44×44 px · tutorial pulável e revisto em "Como jogar"

## 19.6 i18n

- PT-BR único no MVP; 100% textos em `src/services/i18n/pt-BR.json`.
- Moeda `Intl.NumberFormat('pt-BR')` · timer MM:SS · save em ISO.
- Layout preparado para +30% de texto (EN futuro).
