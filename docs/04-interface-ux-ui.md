> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 4. Interface e Experiência (UX/UI)

### 4.1 Fluxo de telas (diagrama Mermaid): Boot → Preload → Menu → Jogo → Pausa → Game Over → Créditos

```mermaid
flowchart TD
    A[Boot: logo + detecção] --> B[Preload: barra + dicas]
    B --> C{Primeira vez?}
    C -- Sim --> D[Intro: 4 quadrinhos]
    C -- Não --> E[Menu principal]
    D --> E
    E --> F[Novo Dia 1]
    E --> G[Continuar: se save]
    E --> H[Como jogar]
    E --> I[Configurações]
    E --> J[Créditos]
    F --> K[Briefing do emprego]
    G --> K
    K --> L[Game: LVL-01/02/03]
    L --> M[Pausa]
    M --> L
    M --> E
    L --> N[Loja entre empregos]
    N --> L
    L --> O[Derrota no emprego]
    O --> L
    O --> E
    L --> P[Resultado do Dia 1: Vitória MVP]
    P --> E
    H --> E
    I --> E
    J --> E
```

Todas as telas de menu em **React**; telas de jogo (mundo) em **Phaser**; HUD em React (acessível) sincronizado via EventBus ≤ 10 Hz.

### 4.2 Wireframes textuais de cada tela

| ID | Tela | Layout (texto) |
|----|------|----------------|
| UI-01 | Boot/Preload | Logo "Projeto Devedor" centro; barra de progresso; dica rotativa ("Soco = pão!"); botão "Toque/clique para começar" (desbloqueio de áudio) |
| UI-02 | Menu | Título + João pixel art; botões: Novo jogo / Continuar / Como jogar / Config / Créditos; rodapé com versão + saldo da dívida (flavor) |
| UI-03 | Intro (quadrinhos) | 4 quadros lado a lado; avançar com Enter/clique; botão Pular |
| UI-04 | Briefing | Nome do emprego, objetivo em 1 linha, controles do emprego, botão "Começar turno" |
| UI-05 | Como jogar | Abas: Controles / Lanchonete / Bombeiro / Dicas; lista curta com ícones |
| UI-06 | Config | Áudio (master/música/SFX), Remapear teclas, Qualidade (alta/baixa), Idioma (só PT-BR no MVP), Acessibilidade (ver §4.6), botão Voltar |
| UI-07 | Pausa | Retomar / Reiniciar emprego / Como jogar / Sair pro menu; mostra objetivo atual |
| UI-08 | Loja | Saldo atual; 4 cards (nome, efeito, preço, Comprar); botão "Próximo emprego"; sem dinheiro = botão desabilitado |
| UI-09 | Resultado do dia | "DIA 1 CONCLUÍDO!", breakdown (lanches R$ X, resgates R$ Y, boss R$ Z, gastos), total; botões: Jogar de novo / Menu |
| UI-10 | Derrota no emprego | Motivo ("Seu HP zerou!" / "O tempo acabou!") + dica; botões: Tentar de novo (< 3 s) / Menu |
| UI-11 | Créditos | Autor, ferramentas (React, Phaser, Vite), licenças, "Feito à mão, sem IA nos assets" |

### 4.3 HUD: elementos, posição, comportamento responsivo

HUD em React, overlay sobre o canvas (pointer-events none exceto botão pausa):

- Topo-esquerda: HP do João (barra + número), status (café/luva ativos com timer).
- Topo-centro: timer do expediente (MM:SS, pisca nos últimos 10 s) + nome do emprego.
- Topo-direita: saldo do dia (R$) + dívida total (R$ 3.500, flavor) + botão pausa ⏸.
- Lanchonete: pedidos sobre a cabeça dos clientes (ícones de ingredientes na ordem; acendem ao acertar) + barra de paciência.
- Bombeiro: "Salvos 1/3" + seta para a saída quando carregando + HP das pessoas próximas (mini-barras).
- Responsivo: layout em % + `clamp()`; mínimo legível em 1024×576 (redimensiona via Scale.FIT; HUD escala com container).

### 4.4 Menus, configurações (áudio, controles, idioma, acessibilidade, qualidade gráfica)

- Áudio: sliders Master / Música / SFX (0–100), persistidos; botão mudo.
- Controles: lista de ações com "clique e aperte a tecla" para remapear; botão restaurar padrão.
- Idioma: PT-BR fixo no MVP; arquitetura com chaves i18n pronta para EN.
- Qualidade: Alta (partículas cheias, shake on) / Baixa (partículas −70%, sem shake, DPR ≤ 1).
- Persistência: `localStorage` (`pd_settings_v1`).

### 4.5 Feedback ao jogador (juice): partículas, screen shake, hit-stop, tweens, sons

| Ação | Visual | Sonoro | Regra |
|------|--------|--------|-------|
| Golpe acerta | Hit-stop 40–60 ms + flash + número de dano + 4 partículas | SFX-001/002 com pitch ±8% | Sempre < 100 ms após input |
| Pedido correto | Ícone acende + popup "+R$" | SFX-006 | |
| Pedido errado | Ícone treme + vermelho | SFX-007 | Sem punição além de 1,5 s |
| Dano no João | Flash vermelho + vinheta + shake 4 px | SFX-003 | Invencível 800 ms piscando |
| Salvamento | Confete + "SALVO! +R$ 100" | SFX-010 | |
| Boss fase 2 | Zoom-punch 1,05× por 300 ms + shake | SFX-015 | Desligável (acessibilidade) |

### 4.6 Acessibilidade (daltonismo, contraste, remapeamento, redução de movimento, legendas, tamanho de fonte, áreas de toque ≥ 44 px)

- Remapeamento de teclas; sem ação que exija > 2 teclas simultâneas além dos combos ensinados (W+J, S+K) — com alternativa em tecla única configurável [SUPOSIÇÃO: U = uppercut, I = voadora].
- Pedidos e paciência nunca dependem só de cor: ícones + forma + texto ("2/4"); modo daltônico troca paleta de feedback (verde/vermelho → azul/laranja).
- Contraste de texto ≥ 4,5:1; fonte mínima 16 px no HUD (escala com `clamp`); opção fonte grande (+25%).
- Reduzir movimento: desliga shake, zoom-punch e flashes (vinheta vira ícone estático).
- Sem NST > 3 flashes/s; aviso de fotossensibilidade na primeira execução.
- Legendas: efeitos sonoros importantes têm equivalente visual (ícones/toasts). Cliques em menus com área ≥ 44×44 px (mesmo no PC, mira conforto). Tutorial pode ser pulado e revisto.

### 4.7 Localização / i18n (idiomas, chaves, formatos)

- MVP: PT-BR único. Todos os textos em `src/services/i18n/pt-BR.json` com chaves (`hud.hp`, `shop.buy`…); sem string hard-coded na UI.
- Formatos: moeda `R$ X` via `Intl.NumberFormat('pt-BR')`; timer MM:SS; data do save ISO.
- Expansão: layouts suportam +30% de texto (EN futuro). Fonte com acentuação completa (ç, ã, é).
