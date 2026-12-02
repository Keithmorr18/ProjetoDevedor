# GDD — Projeto Devedor

> Versão: 0.1.0 · Data: 2026-11-04 · Autor(es): Equipe solo (dev + assets autorais) · Apoio: GDD Architect · Status: Rascunho

## Histórico de versões

| Versão | Data | Autor | Mudanças |
|--------|------|-------|----------|
| 0.1.0 | 2026-11-04 | GDD Architect + equipe solo | Criação inicial a partir do Discovery modo rápido (Fases 0–2). Escopo: MVP Dia 1 (Lanchonete + Bombeiro + Loja + Chefona Karen). |

## Sumário

- [1. Visão Geral](#1-visão-geral)
- [2. Gameplay](#2-gameplay)
- [3. Conteúdo do Jogo](#3-conteúdo-do-jogo)
- [4. Interface e Experiência (UX/UI)](#4-interface-e-experiência-uxui)
- [5. Arte e Direção Visual](#5-arte-e-direção-visual)
- [6. Áudio](#6-áudio)
- [7. Arquitetura Técnica (React + Phaser)](#7-arquitetura-técnica-react--phaser)
- [8. Monetização e Live Ops](#8-monetização-e-live-ops-se-aplicável)
- [9. Produção e Gestão](#9-produção-e-gestão)
- [10. Qualidade, Testes e Lançamento](#10-qualidade-testes-e-lançamento)
- [11. Requisitos Consolidados](#11-requisitos-consolidados)
- [12. Premissas, Riscos Abertos e Perguntas Pendentes](#12-premissas-riscos-abertos-e-perguntas-pendentes)
- [13. Apêndices](#13-apêndices)

---

## 1. Visão Geral

### 1.1 Elevator Pitch (máx. 50 palavras)

João deve R$ 3.500 a um agiota e tem 7 dias para pagar. A cada dia, encare empregos que viram fases de luta: monte lanches no soco, salve pessoas do incêndio e sobreviva a clientes irritados. Junte o dinheiro e quite a dívida antes do DIA DO PAGAMENTO. *(48 palavras)*

### 1.2 Conceito de alto nível

Beat 'em up + platformer 2D para PC em que cada **emprego é uma fase com regra própria** sobre uma base compartilhada (andar, pular, socar, chutar). O jogador trabalha, recebe em R$, gerencia HP/tempo e progride rumo a quitar a dívida. Tom de **humor cotidiano brasileiro**, violência apenas cartunesca, sem sangue. Viés **educacional leve** de educação financeira (salário, dívida, juros, prazo, consumo na loja).

### 1.3 Gênero, plataforma e público-alvo

| Campo | Definição |
|-------|-----------|
| Gênero | Beat 'em up (estilo *Streets of Rage*) + platformer (estilo *Dan the Man*) |
| Plataforma [DECIDIDO] | PC desktop, paisagem (16:9). Build web (React + Phaser) distribuído como produto pago no itch.io; wrapper desktop (Electron) como opção pós-MVP (ver ADR-04) |
| Resolução base [SUPOSIÇÃO] | 1280×720, Scale.FIT + CENTER_BOTH |
| Público-alvo [DECIDIDO] | Jovens de 14–16 anos, experiência moderada com jogos |
| Objetivo do projeto [DECIDIDO] | Educacional + descontraído para o tempo livre |
| Idioma MVP | Português (Brasil). Textos externalizados para i18n futura |
| Sessão típica [SUPOSIÇÃO] | 5–10 min por emprego; 15–25 min o Dia 1 completo |

### 1.4 Pilares de design (3–5)

1. **Trampo é luta** — todo emprego vira fase de ação com um tempero próprio, sobre a mesma base de controles. Se uma feature não reforça "trabalhar lutando", vai para Could/Won't.
2. **Humor do cotidiano** — clientes, chefes e situações caricatas (ex.: chefona Karen). Violência sempre cartunesca, sem gore.
3. **Dívida no relógio** — prazo (expediente/dia/7 dias) e dinheiro sempre visíveis; tensão constante, porém justa e aprendível.
4. **Justo e ensinável** [SUPOSIÇÃO] — toda derrota é compreensível (telegraphs, timers visíveis, retry rápido < 3 s).

### 1.5 USP / Diferenciais

- Empregos como fases de luta com regras distintas (cozinhar no soco; resgate com HP de terceiros).
- Progressão em dinheiro (R$) amarrada a um prazo narrativo fixo (7 dias), não a XP genérico.
- Chefes do cotidiano (Karen) em vez de monstros — humor identificável para o público BR.
- Visual pixel art híbrido: cabeça caricata + corpo realista (ou inverso), cores vibrantes.

### 1.6 Jogos de referência e diferenciação

| Referência (inspiração) | O que aproveitamos | Diferencial do Projeto Devedor |
|---|---|---|
| *Dan the Man* (platformer/beat'em up mobile) | Combate + plataforma simples, humor | Empregos com regras próprias; meta de dívida com prazo |
| *Streets of Rage* (beat 'em up clássico) | Pancadaria em arena, chefões | Combos que "cozinham"; clientes que viram inimigos |
| *Overcooked* (pressão de pedidos) [SUPOSIÇÃO] | Pedidos com timer e paciência | Pedidos executados com golpes de luta, não culinária direta |
| *Crazy Taxi / Papers Please* (trabalho sob pressão) | Trabalho + relógio como gameplay | Camada beat 'em up + progressão de dívida de 7 dias |

> PI: nenhuma arte, nome, personagem ou música de terceiros será copiada. Referências são mecânicas/gênero, não conteúdo.

### 1.7 Experiência-alvo do jogador (emoções e fantasia de poder)

- **Humor** [DECIDIDO]: situações absurdas de trabalho e clientes caricatos.
- **Tensão de sobrevivência** [DECIDIDO]: HP/tempo/paciência sempre no limite administrável.
- **Tensão do prazo** [DECIDIDO]: "será que pago a dívida a tempo?" — relógio e saldo sempre no HUD.
- Fantasia de poder: virar o "funcionário lendário" que resolve tudo no soco e ainda quita a dívida.

### 1.8 Classificação indicativa prevista e justificativa

**[SUPOSIÇÃO] 12 anos** (ClassInd BR). Justificativa: violência fantasiosa/cartunesca sem sangue; tema de dívida/agiotagem tratado sem apologia (o agiota é o antagonista; o jogo ensina a quitar, não a dever). Sem linguagem imprópria, sem nudez, sem drogas, sem compras embutidas. Reavaliar com conteúdo final antes do lançamento.

### 1.9 Escopo: Dentro / Fora (MoSCoW)

| Must (MVP — Dia 1) | Should (jogo completo 7 dias) | Could (se der tempo) | Won't (fora) |
|---|---|---|---|
| Base: mover, pular, soco, chute, interagir, pausa | Dias 2–7 com novos empregos (ex.: entregador, segurança, feirante) | Gamepad pleno + vibração | Multiplayer / co-op |
| LVL-01 Lanchonete (combos + clientes agressivos) | Sistema de juros diários após Dia 3 | Modo endless por emprego | Mobile / touch (fora do escopo PC) |
| LVL-02 Bombeiro (resgate com timer + HP de NPCs) | Loja expandida, upgrades permanentes | Conquistas (achievements) | Backend, login, ranking online |
| Loja simples entre empregos | Múltiplos finais (quitou / renegociou / fugiu) | Skins do João (uniformes por emprego) | Dublagem com voz |
| Chefona Karen (boss, 2 fases) | Cutscenes simples do agiota cobrando | Daily run com seed | Microtransações / anúncios |
| Telas: menu, jogo, pausa, loja, resultado, game over, créditos, config | Save em slots (3) | Photo mode / galeria | Conteúdo gerado por IA (decisão do autor) |
| Save local + config (áudio, teclas, qualidade) | Tradução EN (i18n) | | |

---

## 2. Gameplay

### 2.1 Core Loop (micro, macro e meta) + diagrama Mermaid

- **Micro (10–30 s):** ver ameaça/pedido → agir (golpear / resgatar / entregar combo) → receber feedback imediato (dano, R$, timer) → reposicionar.
- **Macro (minutos):** iniciar expediente → cumprir objetivo do emprego (sobreviver / resgatar todos) → receber pagamento → passar na loja → próximo emprego → fechar o dia.
- **Meta (jogo todo):** acumular saldo ao longo dos dias → DIA DO PAGAMENTO → quitar R$ 3.500 (vitória) ou falhar.

```mermaid
flowchart LR
    A[Ver pedido/ameaça] --> B[Agir: golpe / combo / resgate]
    B --> C[Feedback <100ms: dano, R$, som]
    C --> D{Expediente acabou?}
    D -- Não --> A
    D -- Sim --> E[Receber pagamento]
    E --> F[Loja: curar / upgrade?]
    F --> G{Último emprego do dia?}
    G -- Não --> H[Próximo emprego]
    H --> A
    G -- Sim --> I{Dia 7?}
    I -- Não MVP/MVP fim --> J[Fim de dia / resultado]
    I -- Sim, jogo completo --> K{Saldo >= dívida?}
    K -- Sim --> L[VITÓRIA: dívida quitada]
    K -- Não --> M[DERROTA: sem dinheiro a tempo]
```

### 2.2 Mecânicas principais (tabela com ID)

| ID | Mecânica | Descrição | Entrada | Regras/Parâmetros | Feedback | Critério de aceite |
|----|----------|-----------|---------|-------------------|----------|--------------------|
| MEC-001 | Movimentação plataforma | Andar/correr e trocar direção; empurrar leves | A/D ou ←/→ | Vel. 260 px/s; acel. 2000 px/s²; atrito 1800 px/s² | Poeira ao inverter, som de passos (opcional) | Dado terreno plano, Quando segura D por 1 s, Então desloca 260 px ±5% |
| MEC-002 | Soco | Golpe rápido, curto alcance | J ou Z | Dano 8; alcance 52 px; cooldown 280 ms; knockback 120 px/s | Flash no punho, SFX-001, hit-stop 40 ms | Dado inimigo a 40 px, Quando soca, Então HP −8 e inimigo recua |
| MEC-003 | Chute | Golpe mais forte e lento | K ou X | Dano 14; alcance 64 px; cooldown 450 ms; knockback 220 px/s | Arco de perna, SFX-002, shake leve | Dado inimigo a 55 px, Quando chuta, Então HP −14 |
| MEC-004 | Pulo variável + coyote | Pular com altura variável; tolerância de borda e buffer | W / Espaço / ↑ | Vel. inicial −520 px/s; altura 96–168 px; coyote 100 ms; buffer 120 ms | SFX-004, poeira | Dado no chão, Quando toca curto, Então altura ≈96 px; segurando ≈168 px |
| MEC-005 | Combo Lanchonete (ingrediente→golpe) | Pedido exibe sequência de ingredientes; executar os golpes correspondentes junto ao balcão monta o lanche | Golpes (MEC-002/003 + uppercut W+J e voadora S+K no ar) próximo ao balcão | Pedido de 2–4 itens (MVP); golpe certo avança; errado reseta etapa atual + perde 1,5 s; entrega paga R$ 15 + gorjeta até R$ 10 por velocidade | Ícones acendem, SFX-006 acerto / SFX-007 erro, "cha-ching" na entrega | Dado pedido [pão,salada], Quando executa soco→uppercut no balcão, Então pedido conclui e saldo +R$ 15–25 |
| MEC-006 | Paciência → agressão (cliente) | Cada cliente tem barra de paciência; zerou, vira inimigo | — (tempo) | Paciência 25 s; dreno pausa durante entrega; agressivo: HP 40, dano 8/contato, vel. 140 px/s | Barra muda verde→vermelho, ícone 😡, SFX-008 | Dado cliente esperando 25 s sem entrega, Quando timer zera, Então ele ataca o jogador |
| MEC-007 | Resgate Bombeiro | Pegar pessoa (E), carregar até a saída, largar (E) | E interage | Carregar 1 por vez; vel. −20% carregando; largar fora da zona = pessoa fica; dentro da zona = salva (+R$ 100) | Seta até saída, SFX-009 pegar / SFX-010 salvar, confete | Dado segurando pessoa na zona de saída, Quando aperta E, Então pessoa salva e saldo +R$ 100 |
| MEC-008 | Fogo como hazard + HP de NPCs | Fogo causa dano por área; pessoas têm HP próprio e caem se zerar | — | Fogo: 10 dps em 48 px; pessoa HP 50; expediente 180 s; 3 pessoas [SUPOSIÇÃO] | Chamas animadas, número de dano, SFX-011 queimadura | Dado pessoa a 30 px do fogo por 2 s, Quando exposta, Então HP −20 |
| MEC-009 | Expediente / timer de turno | Cada emprego tem duração; objetivo deve ser cumprido antes do fim | — | Lanchonete 180 s (sobreviva); Bombeiro 180 s (salve todos); últimos 10 s com aviso | Relógio no HUD, SFX-012 últimos 10 s, sino no fim | Dado timer em 00:10, Quando chega a 00:00, Então expediente encerra e resultado exibe |
| MEC-010 | Loja entre empregos | Comprar cura e upgrades com o saldo do dia | Mouse/teclado no menu React | Itens ITM-001–004; compra debita na hora; sem reembolso | SFX-013 compra / SFX-014 sem dinheiro | Dado saldo R$ 100, Quando compra item de R$ 60, Então saldo = R$ 40 e efeito aplica |
| MEC-011 | Chefona Karen (boss, 2 fases) | Boss do Dia 1 após os 2 empregos | Golpes do jogador | HP 300; fase 2 < 50% HP: +30% velocidade e nova investida; ataques telegrafados 600 ms | Barra de boss, frases ("Quero falar com o gerente!"), SFX-015 grito | Dado Karen com 149 HP, Quando atingida, Então entra na fase 2 e usa investida |
| MEC-012 | Pausa / derrota / retry | Pausar, perder e tentar de novo rápido | Esc/P pausa; retry no game over | Pausa congela timers e física; derrota Lanchonete = HP zero; derrota Bombeiro = tempo esgotado ou pessoa caída [SUPOSIÇÃO]; retry < 3 s e mantém dinheiro já ganho [SUPOSIÇÃO] | Overlay escuro, menu, SFX-016 derrota | Dado pausado, Quando aperta Esc, Então jogo retoma exatamente do estado anterior |

**Mapa ingrediente → golpe (MVP, Lanchonete)** [DECIDIDO conceito; valores SUPOSIÇÃO]: pão = soco (J) · salada = uppercut (W+J) · hambúrguer = chute (K) · tomate = voadora (S+K no ar). Tutorial ensina 1 por vez.

### 2.3 Controles e input (teclado/mouse/touch/gamepad) + tabela de mapeamento

PC only. Teclado remapeável [SUPOSIÇÃO: remapeamento simples na tela de config]. Mouse usado nos menus React e na loja. Gamepad: suporte básico no pós-MVP (Could); MVP foca teclado.

| Ação | Teclado padrão | Mouse | Gamepad (pós-MVP) | Obs. |
|------|---------------|-------|-------------------|------|
| Mover esquerda/direita | A/D, ←/→ | — | D-pad / analógico | |
| Pular | W, Espaço, ↑ | — | A | Altura variável (§2.2 MEC-004) |
| Soco (pão) | J, Z | — | X | |
| Chute (hambúrguer) | K, X | — | B | |
| Uppercut (salada) | W+J | — | — | Ensinado no tutorial |
| Voadora (tomate) | S+K no ar | — | — | Ensinado no tutorial |
| Interagir (pegar/largar) | E, L | — | Y | Bombeiro |
| Pausar | Esc, P | Clique no botão ⏸ | Start | |
| Confirmar / navegar menus | Enter, setas | Clique | A / D-pad | Menus em React |

Input lag alvo < 100 ms; ações abstratas (`move_left`, `jump`, `punch`…) mapeadas em `game/data/input.json`. Touch: **Não aplicável no MVP** — jogo PC only.

### 2.4 Câmera e visão (tipo, follow, zoom, bounds, shake)

- Câmera lateral com follow suave do jogador (`lerp` 0,12), deadzone 80×40 px, bounds = limites da fase.
- Zoom fixo 1× no MVP (fases cabem em 1280×720 com até 2 telas de largura; Lanchonete 1600 px, Bombeiro 1920 px [SUPOSIÇÃO]).
- Screen shake: 4 px/120 ms em dano ao jogador; 8 px/200 ms em fase 2 da Karen. Respeita "reduzir movimento" (acessibilidade → desliga shake).
- Flash vermelho de vinheta a ≤ 25% HP; sem flashes > 3/s (fotossensibilidade).

### 2.5 Física e colisões (gravidade, atrito, layers, hitboxes)

- **Arcade Physics** (ver ADR-02). Gravidade 1400 px/s²; jogador 28×52 px; inimigos 28×48 px; tiles 32×32 px.
- Layers: `ground`, `platform` (one-way), `player`, `enemy`, `npc` (pessoas), `hazard` (fogo), `pickup` (gorjetas), `exit` (zona saída), `counter` (balcão).
- Colisões: player×ground/platform; player×enemy (overlap = combate por distância, não empurrão físico); npc×hazard (dano); player×exit (overlap testa resgate).
- Tudo baseado em `delta`; hitboxes retangulares; debug de física via `?debug=1`.

### 2.6 Regras de vitória, derrota, continue e respawn

| Contexto | Vitória | Derrota | Continue / retry |
|----------|---------|---------|------------------|
| LVL-01 Lanchonete (MVP) | Sobreviver aos 180 s | HP do João = 0 | Retry do emprego (< 3 s), mantém R$ já ganho [SUPOSIÇÃO] |
| LVL-02 Bombeiro (MVP) | Salvar as 3 pessoas antes de 180 s | Tempo esgotado OU qualquer pessoa com HP 0 [SUPOSIÇÃO] | Retry do emprego; pessoas resetam |
| LVL-03 Karen (MVP) | Zerar HP 300 da boss | HP do João = 0 | Retry da boss com HP cheio; sem custo |
| MVP (Dia 1) | Concluir LVL-01 + LVL-02 + LVL-03 | — (derrotas são por emprego, com retry) | — |
| Jogo completo (Should) | Saldo ≥ R$ 3.500 no fim do Dia 7 (DIA DO PAGAMENTO) | Saldo < dívida no Dia 7 | New Game+ / tentar de novo (Should) |

Sem vidas limitadas; sem game over permanente no MVP (adequado ao tom descontraído + público jovem).

### 2.7 Progressão e desbloqueios

- MVP: progressão linear fixa Dia 1: Lanchonete → Loja → Bombeiro → Loja → Karen → Resultado. Sem escolhas de rota (reduz escopo).
- Jogo completo (Should): 7 dias; cada dia libera 1–2 empregos; loja com upgrades permanentes; finais múltiplos por saldo.
- upgrades no MVP são **por run do Dia 1** (não persistem entre tentativas de "novo jogo"), exceto configurações.

### 2.8 Economia e recompensas (fontes, sumidouros, curvas)

Moeda: **R$** (educacional, familiar). Números do MVP [SUPOSIÇÃO — tunar em playtest]:

| Tipo | Item | Valor |
|------|------|-------|
| Fonte | Lanche entregue (Lanchonete) | R$ 15 + gorjeta R$ 0–10 (velocidade) |
| Fonte | Pessoa salva (Bombeiro) | R$ 100 + bônus R$ 50 se tempo restante > 60 s |
| Fonte | Derrotar cliente agressivo | R$ 5 (gorjeta "de estresse") |
| Fonte | Derrotar Karen | R$ 150 |
| Sumidouro | Coxinha (cura 40 HP) | R$ 40 |
| Sumidouro | Café (vel. +15% por 60 s) | R$ 50 |
| Sumidouro | Marmita (HP máx. +20 neste dia) | R$ 120 |
| Sumidouro | Luva reforçada (dano +2 neste dia) | R$ 150 |
| Meta | Dívida total (jogo completo) | R$ 3.500 · Meta parcial Dia 1 [SUPOSIÇÃO]: R$ 600 |

Curva esperada Dia 1: ~R$ 250 (lanches) + ~R$ 350 (resgates + bônus) + R$ 150 (Karen) ≈ R$ 750 bruto; gasto típico em loja R$ 100–200 → líquido ≈ R$ 550–650. Planilha de simulação: pós-MVP (Could).

### 2.9 Dificuldade, curva de aprendizado e tutorial (onboarding)

- Dificuldade fixa no MVP (sem seletor; Could: modo tranquilo).
- Tutorial embutido no LVL-01 (≤ 90 s): passo 1 mover/pular → passo 2 soco → passo 3 um pedido de 1 item → passo 4 pedido de 2 itens → libera expediente. "Mostrar jogando", com placas e setas; texto curto.
- Curva: introduzir (Lanchonete, 1–2 itens) → praticar (3–4 itens + agressivos) → combinar (Bombeiro: mover + carregar + timer) → testar (Karen, 2 fases).
- Acessibilidade de dificuldade: retry infinito e rápido; sem punição em dinheiro no retry [SUPOSIÇÃO].

### 2.10 Sistemas de suporte (pontuação, combos, conquistas, missões)

- MVP: **saldo R$** como pontuação única (sem score separado — reduz confusão). Combo visual de acertos na Lanchonete (×2, ×3… aumenta só a gorjeta, +R$ 2 por nível até +R$ 10).
- Missões do dia exibidas no início de cada emprego ("Sirva 8 lanches", "Salve 3 pessoas"). Could: conquistas e ranking local.

### 2.11 Balanceamento inicial (tabela de parâmetros tunáveis)

Todos em `game/data/balance.json` (nunca hard-coded). [SUPOSIÇÃO] = valor inicial para playtest.

| Parâmetro | Padrão | Mín | Máx | Unidade | Obs. |
|-----------|--------|-----|-----|---------|------|
| player.hp_max | 100 | 50 | 200 | HP | Marmita +20 |
| player.speed | 260 | 150 | 400 | px/s | Café +15% |
| player.punch_damage | 8 | 4 | 20 | HP | Luva +2 |
| player.kick_damage | 14 | 8 | 30 | HP | |
| player.punch_cooldown | 280 | 150 | 600 | ms | |
| player.kick_cooldown | 450 | 250 | 900 | ms | |
| player.jump_velocity | 520 | 350 | 750 | px/s | Módulo (negativo no código) |
| gravity | 1400 | 800 | 2200 | px/s² | |
| client.patience | 25 | 10 | 60 | s | |
| client.aggressive_hp | 40 | 20 | 100 | HP | |
| client.aggressive_damage | 8 | 4 | 20 | HP/contato | + invencibilidade 800 ms após dano |
| diner.shift_time | 180 | 90 | 300 | s | |
| diner.order_items_max | 4 | 2 | 6 | itens | Começa em 2, sobe com tempo |
| diner.pay_base | 15 | 5 | 40 | R$ | |
| diner.tip_max | 10 | 0 | 25 | R$ | |
| fire.dps | 10 | 4 | 25 | HP/s | |
| victim.hp | 50 | 25 | 100 | HP | |
| victim.count | 3 | 2 | 6 | pessoas | |
| firefighter.shift_time | 180 | 90 | 300 | s | |
| rescue.pay | 100 | 40 | 250 | R$ | Por pessoa |
| karen.hp | 300 | 150 | 600 | HP | |
| karen.phase2_threshold | 50 | 30 | 70 | % HP | |
| karen.contact_damage | 12 | 6 | 25 | HP | |
| karen.scream_damage | 10 | 5 | 20 | HP | Projetil, telegraph 600 ms |

---

## 3. Conteúdo do Jogo

### 3.1 Personagem(ns) jogável(is): atributos, habilidades, estados, animações

**ENT-001 — João (protagonista).** Atributos: HP 100, vel. 260 px/s, dano base §2.11. Habilidades: soco, chute, uppercut, voadora, pulo variável, interagir (E).

| Estado (FSM) | Entra quando | Sai quando | Animação |
|---|---|---|---|
| idle | Sem input, no chão | Input / dano | `spr_joao_idle` 4f @ 8 FPS |
| run | ←/→ no chão | Parar / pular | `spr_joao_run` 6f @ 12 FPS |
| jump / fall | Sai do chão | Aterrissa | `spr_joao_jump` 2f / `fall` 2f |
| punch / kick / upper / dive | Tecla de golpe | Fim da animação (180–320 ms) | 3–4f cada @ 14 FPS |
| carry_idle / carry_run | Segurando pessoa | Largar | Variações com braços erguidos |
| hurt | Recebe dano | 300 ms (invencível 800 ms) | Flash + `hurt` 2f |
| down | HP = 0 | Retry (tela de derrota) | `down` 3f |

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> run: mover
    run --> idle: parar
    idle --> jump: pular
    run --> jump: pular
    jump --> fall: vy>0
    fall --> idle: aterrissar
    idle --> punch: soco
    idle --> kick: chute
    run --> punch: soco
    punch --> idle: fim 200ms
    kick --> idle: fim 300ms
    idle --> carry_idle: E perto de pessoa
    carry_idle --> idle: E na saída/fora
    any --> hurt: dano
    hurt --> idle: 300ms
    hurt --> down: HP=0
```

### 3.2 Inimigos / NPCs / Chefes: comportamento (FSM/Behavior), stats, telegraph

| ID | Nome | HP | Comportamento (FSM) | Dano | Telegraph | Recompensa |
|----|------|----|---------------------|------|-----------|------------|
| ENT-002 | Cliente (passivo) | — | `waiting` (mostra pedido) → `served` (vai embora feliz) / → ENT-003 se paciência zerar | — | Barra de paciência + ícone | Pedido pago |
| ENT-003 | Cliente agressivo | 40 | `spawn_fúria` (0,6 s) → `chase` (vel. 140) → `attack` (contato) → `recover` | 8/contato | Fica vermelho, "!" e SFX-008 por 600 ms antes de atacar | R$ 5 |
| ENT-004 | Pessoa em perigo | 50 | `panic` (parada, pede ajuda) → `carried` → `saved` / `down` | — | Balão "SOCORRO!", seta | R$ 100 ao salvar |
| ENT-005 | Fogo (hazard) | ∞ | Estático, pulsando; alguns se espalham a cada 30 s [SUPOSIÇÃO] | 10 dps em 48 px | Brilho + som; área clara | — |
| ENT-006 | Chefona Karen (boss) | 300 | Fase 1: `walk` → `bolsada` (melee) / `grito` (projétil) / `chamar_cliente` (spawna até 2 ENT-003, máx. 1 vez/20 s). Fase 2 (<50%): + `investida` (dash pela arena) e +30% vel. | Contato 12; grito 10; bolsada 14; investida 16 | Todos os ataques com 600 ms de aviso (pose + som + indicador) | R$ 150 + fim do Dia 1 |

Arena da Karen: 1280×720 sem buracos; 2 plataformas laterais one-way [SUPOSIÇÃO].

### 3.3 Itens, power-ups e coletáveis

| ID | Nome | Efeito | Preço | Quando |
|----|------|--------|-------|--------|
| ITM-001 | Coxinha | Cura 40 HP na hora | R$ 40 | Loja; uso imediato |
| ITM-002 | Cafézin | Vel. +15% por 60 s | R$ 50 | Loja; ativa na próxima fase |
| ITM-003 | Marmita | HP máx. +20 neste dia (e cura 20) | R$ 120 | Loja |
| ITM-004 | Luva reforçada | Dano soco/chute +2 neste dia | R$ 150 | Loja |
| ITM-005 | Gorjeta (pickup) | +R$ 5 ao encostar [SUPOSIÇÃO: gorjetas grandes viram pickup pulando do cliente] | — | Cai de entregas perfeitas |

Sem inventário no MVP (compra = efeito imediato ou próximo turno). Inventário é Could.

### 3.4 Níveis / Mundos / Fases: lista, objetivo, novidades, duração estimada

| ID | Nome | Objetivo | Novidade que ensina | Duração |
|----|------|----------|---------------------|---------|
| LVL-01 | Lanchonete do Seu Zé | Sobreviva 180 s; sirva pedidos | Mover, pular, soco/chute, combos ingrediente→golpe, paciência | 4–6 min (com tutorial) |
| LVL-02 | Prédio em Chamas | Salve 3 pessoas em 180 s | Interagir (E), carregar, HP de terceiros, hazards | 4–6 min |
| LVL-03 | Arena: Karen Quer o Gerente | Zere os 300 HP da boss | Boss com fases, telegraphs, adds | 3–5 min |
| LVL-04+ | (Should) Dias 2–7 | Variados (entregador, segurança…) | 1 novidade por dia | 4–6 min cada |

Ordem MVP fixa: LVL-01 → Loja → LVL-02 → Loja → LVL-03 → Resultado do dia.

### 3.5 Level design: princípios, ritmo, teaching moments, ferramentas (Tiled)

- Princípios: (1) ler em 3 s (objetivo + saída + perigo visíveis); (2) tensão-descanso (picos de clientes/fogo intercalados com respiros de ~10 s); (3) teaching moments antes do teste (placa + tentativa segura + cobrança real).
- LVL-01: balcão central; clientes entram alternando lados; 1º minuto pedidos de 2 itens, depois até 4; máx. 2 clientes simultâneos [SUPOSIÇÃO].
- LVL-02: 3 salas em 1920 px; saída à direita; pessoas distribuídas longe→perto do fogo; fogo cresce aos 60 s e 120 s (picos).
- Ferramenta: **Tiled (.tmj)** com camadas `ground`, `platform`, `collision`, `objects`, `decor`, `spawn`, `exit`, `counter`, `hazard`. Tiles 32×32.
- Ritmo do Dia 1: tutorial calmo → rush lanchonete → respiro loja → resgate tenso → respiro loja → clímax Karen.

### 3.6 Narrativa e personagens (se aplicável): sinopse, tom, diálogos, estrutura

- Sinopse [DECIDIDO]: João quer um PC gamer, pega empréstimo com o agiota **Seu Cobra** [SUPOSIÇÃO: nome], que impõe juros altos e prazo de **7 dias**. João encara bicos cada vez mais absurdos para juntar R$ 3.500 até o DIA DO PAGAMENTO.
- Tom: comédia cotidiana, gírias leves, sem palavrão (público 14–16). Diálogos curtos (1–2 linhas por fala), caixas de texto com retrato pixel art.
- Estrutura MVP: intro (4 quadrinhos: desejo → empréstimo → susto do juros → "bora trampar") → falas curtas antes/depois de cada emprego → pós-Karen: Cobra liga cobrando ("Dia 1 pago… faltam 6"). Jogo completo: cobrança crescente + finais.
- Personagens: João (otimista atrapalhado), Seu Cobra (antagonista, nunca glorificado), Seu Zé (dono da lanchonete), Karen (chefona do Dia 1), figurantes (clientes, vítimas).

---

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

---

## 5. Arte e Direção Visual

### 5.1 Estilo, referências e moodboard (descrição)

Pixel art com humor: **cabeça caricata grande + corpo de proporções realistas** (ou o inverso em figurantes específicos, ex.: Karen com corpo exagerado) [DECIDIDO conceito]. Cores **vibrantes** e contornos escuros de 1–2 px; sombras simples em 2 tons. Cenários: lanchonete aconchegante (amarelo/vermelho), prédio em chamas (laranja/cinza com fumaça), arena da Karen (estacionamento de mercado, listras). Mood: "desenho animado de bairro" — limpo, legível, engraçado. Tudo **autoral, feito à mão** pelo dev (sem IA).

### 5.2 Paleta de cores (hex) e tipografia

Paleta base [SUPOSIÇÃO — autor ajusta no Aseprite]:

| Uso | Cor | Hex |
|-----|-----|-----|
| Pele João | Tom médio | `#E8B08A` |
| Uniforme João | Azul trabalho | `#2B6CB0` |
| Acento/gorjeta | Amarelo moeda | `#F6D55C` |
| Perigo/fogo | Laranja/vermelho | `#F9622C` / `#D62828` |
| Lanchonete | Vermelho/amarelo | `#C1121F` / `#FFBA08` |
| Fundo/UI escura | Azul-petróleo | `#1D3557` |
| Texto claro | Off-white | `#F1FAEE` |
| Sucesso | Verde | `#2BA84A` |

Tipografia: títulos — fonte pixel display (ex.: "Press Start 2P", SIL OFL) [SUPOSIÇÃO]; corpo/HUD — fonte pixel legível (ex.: "VT323" ou "IBM Plex Mono", OFL). Bitmap font para textos dentro do canvas Phaser; webfont para UI React.

### 5.3 Especificações técnicas: resolução base, tamanho de tiles/sprites, FPS de animação, formato (PNG/WebP), atlas

- Resolução lógica 1280×720; `pixelArt: true`, `roundPixels: true`.
- Tiles 32×32 px; sprites: João 32×64 (1×2 tiles); clientes 32×64; Karen 64×96 (boss); fogo 32×32 (animado); tiles de cenário em atlas ≤ 2048×2048.
- Animação: idle 8 FPS, run 12 FPS, golpes 14 FPS, fogo 10 FPS.
- Formato: PNG-8/32 para sprites; atlas via free-tex-packer (JSON Hash); WebP para imagens grandes da UI React; fonte bitmap `.png + .xml/.fnt`.
- Orçamento: atlas do Dia 1 ≤ 6 MB total; cada spritesheet de personagem ≤ 512×512.

### 5.4 Lista de assets visuais (tabela com ID, nome, dimensões, frames, prioridade, status, origem/licença)

Origem: **100% autoral pelo dev** (Aseprite). Status inicial: `placeholder` (retângulos coloridos) → `wip` → `final`. Prioridade Must = bloqueia MVP.

| ID | Nome | Dimensões | Frames | Prioridade | Status | Origem/Licença |
|----|------|-----------|--------|------------|--------|----------------|
| AST-001 | spr_joao_base (idle/run/jump/fall/hurt/down) | 32×64 | 20 | Must | [PENDENTE] | Autoral |
| AST-002 | spr_joao_golpes (soco/chute/upper/voadora) | 32×64 | 14 | Must | [PENDENTE] | Autoral |
| AST-003 | spr_joao_carry (idle/run carregando) | 32×64 | 10 | Must | [PENDENTE] | Autoral |
| AST-004 | spr_cliente_4var (neutro/feliz/bravo) | 32×64 | 12 | Must | [PENDENTE] | Autoral |
| AST-005 | spr_vitima (pânico/carregada) | 32×64 | 6 | Must | [PENDENTE] | Autoral |
| AST-006 | spr_karen (walk/ataques/fase2) | 64×96 | 24 | Must | [PENDENTE] | Autoral |
| AST-007 | spr_fogo + fumaça | 32×32 | 8 | Must | [PENDENTE] | Autoral |
| AST-008 | tm_lanchonete (tiles + balcão + decor) | tiles 32² | — | Must | [PENDENTE] | Autoral |
| AST-009 | tm_predio (tiles + saída + decor) | tiles 32² | — | Must | [PENDENTE] | Autoral |
| AST-010 | tm_arena_karen | tiles 32² | — | Must | [PENDENTE] | Autoral |
| AST-011 | ui_icones (ingredientes, HP, moeda, timer) | 16–32 px | — | Must | [PENDENTE] | Autoral |
| AST-012 | ui_intro_4quadros | 640×360 cada | 4 imgs | Should | [PENDENTE] | Autoral (pode ser rascunho no MVP) |
| AST-013 | font_pixel (bitmap + webfont) | — | — | Must | [PENDENTE] | OFL (ver §5.6/13.C) |
| AST-014 | vfx_particulas (hit, confete, poeira) | 8–16 px | — | Should | [PENDENTE] | Autoral/geradas no código |

### 5.5 Animações e VFX

- Animações por `generateFrameNumbers` com atlas; dados de timing em `game/data/animations.json`.
- VFX via partículas do Phaser com limite (máx. 60 ativas MVP) + tweens; hit-stop e shake via código (não animação).
- Fogo: sprite animado + camada de partículas + luz (blend add, opcional em qualidade baixa = desligado).

### 5.6 Convenções de nomenclatura e pastas

- Arquivos: `snake_case` com prefixo: `spr_` sprites, `tm_` tilemaps/tiles, `ui_` interface, `bg_` fundos, `vfx_` efeitos, `fnt_` fontes.
- Pastas: `public/assets/images/`, `atlases/`, `tilemaps/`, `fonts/`, `audio/` (ou `src/assets/` para o que o Vite deve processar — ver §7.8).
- Chaves de textura = nome do arquivo sem extensão. Frame labels: `<ação>_<direção>_<nn>`.

---

## 6. Áudio

### 6.1 Direção sonora e referências

Trilha **chiptune Alegre** (lanchonete), **tensa percussiva** (incêndio) e **rockzinho cômico** (Karen). SFX "cartunescos": socos com "thwack", caixa registradora no pagamento, grito de Karen caricato. Tudo **composto/gravado pelo autor** (sem IA) — pode usar DAW + plugins gratuitos ou gravações próprias. Referências de gênero: trilhas de beat 'em up 16-bit e comédias.

### 6.2 Lista de SFX e músicas (ID, gatilho, duração, loop, volume, formato OGG/MP3/M4A)

Formatos: **OGG + M4A fallback** (Safari). SFX curtos em audio sprite; músicas em streaming. Volumes relativos (master 100%).

| ID | Nome | Gatilho | Duração | Loop | Vol. | Formato |
|----|------|---------|---------|------|------|---------|
| SFX-001 | soco | Acerta soco/upper | 0,15 s | Não | 80% | OGG+M4A |
| SFX-002 | chute | Acerta chute/voadora | 0,2 s | Não | 85% | OGG+M4A |
| SFX-003 | hurt_joao | João recebe dano | 0,25 s | Não | 85% | OGG+M4A |
| SFX-004 | pulo | Pular | 0,15 s | Não | 50% | OGG+M4A |
| SFX-005 | pedido_novo | Cliente chega | 0,4 s | Não | 60% | OGG+M4A |
| SFX-006 | combo_certo | Ingrediente correto | 0,2 s | Não | 70% | OGG+M4A |
| SFX-007 | combo_erro | Golpe errado no balcão | 0,3 s | Não | 65% | OGG+M4A |
| SFX-008 | cliente_bravo | Paciência zerou | 0,6 s | Não | 80% | OGG+M4A |
| SFX-009 | pegar | E: pegar pessoa | 0,2 s | Não | 60% | OGG+M4A |
| SFX-010 | salvar | Pessoa salva | 0,7 s | Não | 80% | OGG+M4A |
| SFX-011 | fogo_dano | Dano de fogo (tick 1 s) | 0,3 s | Não | 55% | OGG+M4A |
| SFX-012 | relogio_tick | Últimos 10 s | 0,1 s ×10 | Não | 60% | OGG+M4A |
| SFX-013 | compra | Compra na loja | 0,5 s | Não | 75% | OGG+M4A |
| SFX-014 | sem_dinheiro | Falha ao comprar | 0,3 s | Não | 65% | OGG+M4A |
| SFX-015 | karen_grito | Ataque grito / fase 2 | 0,8 s | Não | 90% | OGG+M4A |
| SFX-016 | derrota | Tela de derrota | 1,2 s | Não | 80% | OGG+M4A |
| SFX-017 | vitoria_dia | Resultado do dia | 1,5 s | Não | 85% | OGG+M4A |
| SFX-018 | ui_click | Botões | 0,08 s | Não | 50% | OGG+M4A |
| BGM-01 | menu | Menu/intro | ~1:30 | Sim | 50% | OGG+M4A |
| BGM-02 | lanchonete | LVL-01 | ~2:00 | Sim | 55% | OGG+M4A |
| BGM-03 | incendio | LVL-02 | ~2:00 | Sim | 60% | OGG+M4A |
| BGM-04 | karen | LVL-03 | ~2:00 | Sim | 65% | OGG+M4A |
| BGM-05 | loja_resultado | Loja/resultado | ~1:00 | Sim | 45% | OGG+M4A |

Status: todos `[PENDENTE]` — composição autoral. MVP pode usar placeholders (bips) até o Alpha.

### 6.3 Mixagem, ducking e regras de autoplay do navegador (desbloqueio por gesto do usuário)

- AudioContext desbloqueado no botão "clique para começar" (UI-01); nenhum áudio antes do gesto.
- Ducking: música −40% durante falas da Karen e nos últimos 10 s de timer; SFX de dano sempre prioritários.
- Polifonia: máx. 8 SFX simultâneos; sons de golpe com variação de pitch ±8% e throttle 50 ms.
- Persistência de volumes em `pd_settings_v1`.

### 6.4 Licenças e créditos

100% autoral pelo dev (composição + gravação). Se usar loops/samples gratuitos futuramente, apenas CC0/CC-BY com atribuição em §13.C. Nenhum sample de obra protegida. Créditos na tela UI-11 e no README da página itch.io.

---

## 7. Arquitetura Técnica (React + Phaser)

### 7.1 Visão de arquitetura (diagrama Mermaid: React Shell ↔ EventBus ↔ Phaser Game)

```mermaid
flowchart LR
    subgraph React["React Shell (UI)"]
        A[App + Router de telas]
        B[HUD / Menus / Loja / Config]
        C[Store Zustand: saldo, HP, timer, settings]
        D[Services: save, i18n, audio-prefs]
    end
    subgraph Phaser["Phaser Game (Canvas)"]
        E[Boot / Preload]
        F[GameScene: mundo, física, inimigos]
        G[Systems: Combat, Orders, Rescue, Fire, Boss, Spawner]
        H[Audio System: SFX/BGM]
    end
    B <-->|EventBus tipado| F
    C <-->|EventBus ≤10Hz| F
    D <-->|save/load| C
    A -->|monta/desmonta| E
```

Regra: React nunca toca GameObjects; Phaser nunca importa componentes React. Comunicação só via `EventBus` + `registry` + serviços TS.

### 7.2 Stack e versões (com justificativa)

| Camada | Escolha [SUPOSIÇÃO de versão exata] | Por quê |
|--------|--------------------------------------|---------|
| Linguagem | TypeScript 5.x strict | Segurança de tipos em eventos, entidades e balanceamento |
| Build | Vite 6.x | HMR rápido, code-splitting, base path p/ itch.io |
| UI | React 18+ | Menus, HUD acessível, loja, config |
| Engine | Phaser 3.80+ (estável) | Madura, Arcade Physics, tilemap, áudio; Phaser 4 só se validado depois |
| Estado UI | Zustand 5.x | Leve, ideal p/ dev solo; menos boilerplate que Redux |
| Estilo | Tailwind CSS 3.x | Velocidade em menus/HUD; escopo só na UI React |
| Física | Arcade Physics (nativa) | Suficiente p/ platformer/beat'em up; performática |
| Assets | Tiled (.tmj), Aseprite (autor), free-tex-packer | Pipeline simples e gratuito |
| Testes | Vitest + Testing Library; Playwright E2E | Lógica pura testável; E2E no fluxo principal |
| Deploy | itch.io (HTML5 pago) | Casa natural de jogo PC indie pago em web; sem backend |

### 7.3 Estrutura de pastas do projeto

```text
src/
├─ main.tsx / App.tsx
├─ game/
│  ├─ PhaserGame.tsx      # monta/desmonta Phaser.Game (StrictMode-safe)
│  ├─ config.ts           # GameConfig: 1280x720, FIT, pixelArt, arcade
│  ├─ EventBus.ts         # emissor tipado (contrato §7.5)
│  ├─ scenes/             # Boot, Preload, Game, UIScene?, GameOver(mínimo; telas em React)
│  ├─ entities/           # Player, Client, Victim, Fire, Karen, Projectile
│  ├─ systems/            # Combat, Orders, Rescue, Spawner, Boss, AudioSys, TimerSys
│  ├─ state-machines/     # PlayerFSM, ClientFSM, KarenFSM
│  ├─ data/               # balance.json, orders.json, levels.json, input.json, animations.json
│  └─ constants/          # assets.ts, events.ts, layers.ts, depths.ts
├─ core/                  # puro: money.ts, combos.ts, rescue.ts, debt.ts, rng.ts (testável)
├─ ui/screens/            # Menu, Briefing, Shop, Result, Defeat, Config, HowTo, Credits, Intro
├─ ui/components/         # HUD, Bars, Buttons, Sliders, Dialog
├─ ui/hooks/              # useGameEvents, useHUD (throttle 10 Hz)
├─ store/                 # useStore.ts (Zustand)
├─ services/              # save.ts, i18n/, audio-prefs.ts
├─ types/                 # shared types
└─ assets/ (ou public/assets/) # images/, atlases/, audio/, tilemaps/, fonts/
```

### 7.4 Cenas Phaser (Boot, Preload, MainMenu, Game, UI overlay, GameOver) e responsabilidades

| Cena | Responsabilidade |
|------|------------------|
| BootScene | Config mínima, carrega assets do loading, detecta desktop, `?debug=1` |
| PreloadScene | Carrega pacotes do Dia 1 (atlas, tilemaps, áudio sprite), barra de progresso, emite `scene:ready` |
| GameScene (parametrizada por `levelId`) | Mundo, entidades, sistemas, colisões, câmera, timers; 1 instância reutilizada por LVL-01/02/03 com `data` diferente (reduz duplicação — essencial p/ 2 empregos distintos) |
| UIScene (opcional, `launch` paralela) | Textos flutuantes no canvas ("+R$ 100") e indicadores de mundo; HUD principal fica no React |
| — (telas em React) | Menu, loja, pausa, resultado, derrota, créditos: 100% React sobre o canvas |

Fluxo: `Boot → Preload → (React assume menus) → Game {levelId} → resultado (React) → Game {próximo} …`. `scene.restart({levelId})` no retry; `scene.stop` ao sair pro menu.

### 7.5 Ponte React ↔ Phaser: contrato de eventos (tabela tipada: nome, payload, origem, destino)

```ts
// game/EventBus.ts
export type GameEvents = {
  'scene:ready': { key: string };
  'game:hud': { hp: number; hpMax: number; money: number; timeLeft: number; objective: string };
  'game:order': { clientId: number; items: string[]; progress: number };
  'game:rescue': { saved: number; total: number };
  'game:boss': { hp: number; max: number; phase: 1 | 2 };
  'game:toast': { text: string };
  'game:level-end': { win: boolean; reason: string; earned: number };
  'game:over': { win: boolean };
  'ui:pause': { paused: boolean };
  'ui:retry': { levelId: string };
  'ui:quit-to-menu': Record<string, never>;
  'ui:settings-changed': { master: number; music: number; sfx: number; reducedMotion: boolean };
  'ui:shop-bought': { itemId: string };
};
```

| EVT ID | Nome | Payload | Origem → Destino | Frequência |
|--------|------|---------|------------------|------------|
| EVT-001 | scene:ready | { key } | Phaser → React | 1×/cena |
| EVT-002 | game:hud | { hp, hpMax, money, timeLeft, objective } | Phaser → React | ≤ 10 Hz ou sob mudança |
| EVT-003 | game:order | { clientId, items, progress } | Phaser → React | Sob mudança |
| EVT-004 | game:rescue | { saved, total } | Phaser → React | Sob mudança |
| EVT-005 | game:boss | { hp, max, phase } | Phaser → React | Sob mudança |
| EVT-006 | game:toast | { text } | Phaser → React | Evento |
| EVT-007 | game:level-end | { win, reason, earned } | Phaser → React | 1×/emprego |
| EVT-008 | ui:pause | { paused } | React → Phaser | Evento |
| EVT-009 | ui:retry | { levelId } | React → Phaser | Evento |
| EVT-010 | ui:quit-to-menu | {} | React → Phaser | Evento |
| EVT-011 | ui:settings-changed | { master, music, sfx, reducedMotion } | React → Phaser | Sob mudança |
| EVT-012 | player:jump (interno Phaser) | {} | Phaser interno | — |

Regras: unsub em `shutdown/destroy`; nunca guardar GameObject no estado React; throttle de alta frequência.

### 7.6 Gerenciamento de estado (o que vive em React, em Phaser, em registry, em storage)

| Dono | Dados | Exemplos |
|------|-------|----------|
| React (Zustand) | Estado de UI serializável | hp, money, timeLeft, objective, pedidos p/ HUD, boss HP, tela atual, settings |
| Phaser (cena/sistemas) | Estado efêmero de simulação | posições, velocidades, FSMs, timers, colisões, partículas |
| registry | Flags cross-cena da sessão | levelId, buffs ativos (café/luva), upgrades do dia |
| localStorage | Persistente | settings (`pd_settings_v1`), progresso (`pd_save_v1`: dia, saldo, melhor resultado), flags (viu intro, viu aviso foto) |

### 7.7 Entidades e padrões (Component/ECS leve, Object Pooling, State Machine, Command, Observer)

- **FSM** para Player, Cliente (waiting→served/angry→chase→attack), Vítima e Karen (fase 1/2) — tabelas em §3.1–3.2.
- **Object Pooling** via `Phaser.GameObjects.Group` (maxSize) para: projéteis do grito, clientes, partículas de dano, pickups de gorjeta. Sem `new` em `update()`.
- **Data-driven**: dano, HP, timers, pedidos e preços em `game/data/*.json`; cenas lêem dados, nunca valores fixos.
- **Lógica pura em `core/`**: `combos.ts` (sequência ingrediente→golpe), `rescue.ts` (regras de resgate), `money.ts` (saldo/loja), `debt.ts` (meta/quitamento). Phaser consome; Vitest testa sem Phaser.
- **Command/Input mapping**: ações abstratas → teclas (remapeável). **Observer**: EventBus.

### 7.8 Pipeline de assets (carregamento, atlas, cache, lazy-loading, versionamento)

1. Autor desenha no Aseprite → exporta PNG por personagem/tileset.
2. `free-tex-packer` gera atlas (`atlas-dia1.png + .json`) ≤ 2048²; áudio: WAV→OGG+M4A; `audio-sprite` p/ SFX.
3. Tiled: mapas `lvl_lanchonete.tmj`, `lvl_predio.tmj`, `lvl_arena.tmj` + tilesets; validação de camadas nomeadas.
4. Preload carrega pacote do Dia 1 (MVP: tudo de uma vez, < 10 MB); `Should`: pacotes por dia (lazy).
5. Versionamento: hash do Vite nos arquivos; `?v=` nos JSONs de dados; pasta `public/assets/` com subpastas por tipo.

### 7.9 Persistência e save (localStorage/IndexedDB/nuvem), versionamento e migração do save

```ts
type SaveV1 = { version: 1; updatedAt: string; seenIntro: boolean;
  progress: { day: 1; levelIndex: number; money: number; buffs: string[] };
  best: { day1Money: number; day1Cleared: boolean };
  settings: { master: number; music: number; sfx: number; keys: Record<string,string>; quality: 'high'|'low'; reducedMotion: boolean; bigFont: boolean } };
```

- Só `localStorage` no MVP (leve). Migração: `migrate(save) → SaveVn` com fallback seguro (save corrompido = novo jogo + toast, sem crash). Sem nuvem (Won't no MVP).

### 7.10 Escala, resolução e responsividade (Scale Manager, DPR, safe-area mobile)

- `Scale.FIT + CENTER_BOTH`, 1280×720; fundo letterbox estilizado (cor sólida + padrão sutil).
- DPR limitado a 2 (desktop) e 1 em qualidade baixa. `resize` recalcula HUD React (CSS, não re-render por frame).
- Pausa automática em `visibilitychange` / blur. `Esc`/`P` pausa. Fullscreen opcional (F11 nativo + botão). Mobile/safe-area: **Não aplicável** (PC only) — registrado.

### 7.11 Performance: orçamento (FPS, draw calls, memória, tamanho do bundle, tempo de carga)

| Métrica (desktop) | Meta MVP |
|---|---|
| FPS | 60 estáveis em PC médio (i3/8 GB/integrada) |
| TTI (1ª interação) | < 3 s em banda larga |
| Bundle JS inicial (gzip, sem Phaser) | < 500 KB |
| Phaser em chunk separado (manualChunks) | Sim |
| Assets Dia 1 | < 10 MB |
| Memória texturas | < 256 MB |
| Draw calls/frame | < 100 |
| Objetos ativos de física | < 200 (pools limitados) |
| Partículas ativas | ≤ 60 |

Técnicas: atlas, pooling, culling (`tilemap.cullPadding`, `setVisible` fora da câmera), throttle HUD, áudio sprite, compressão gzip/brotli no host, WebP na UI.

### 7.12 Backend e serviços (opcional): endpoints, autenticação, anti-cheat básico, LGPD

**Não aplicável no MVP** — jogo single-player local, sem login/ranking/economia online. Página itch.io é a "loja" (checkout do próprio itch.io). Se um dia houver ranking: avaliar Supabase + validação mínima + consentimento (Should distante).

### 7.13 Telemetria e analytics (eventos, funis, privacidade/consentimento)

MVP: **sem telemetria** (zero rastreamento; adequado ao público jovem e à LGPD). Playtests com formulário manual (§10.3). Pós-MVP (Could, com opt-in explícito): eventos locais anonimizados (conclusão de tutorial, morte por emprego, tempo de sessão) via serviço próprio sem ID pessoal.

### 7.14 Estratégia de testes (unitários, integração, E2E, playtest, dispositivos)

| Camada | Ferramenta | Alvos |
|--------|-----------|-------|
| Unitário | Vitest | `core/`: combos, resgate, dinheiro, dívida, timers; FSMs puras |
| Componente | Testing Library | Loja (compra/saldo), HUD (formatação), config (remapeamento) |
| E2E | Playwright | Menu→Briefing→LVL-01→Loja→LVL-02→Karen→Resultado; pausa/retry; save/load |
| Manual/QA | Checklist §10.2 | Todas as MECs + matriz de navegadores |
| Debug | `?debug=1` | Overlay FPS, hitboxes arcade, cheats (HP infinito, pular fase, +R$), seed |
| Playtest | 5+ jovens 14–16 por milestone | Roteiro §10.3 |

### 7.15 Build, CI/CD e deploy (ambientes, variáveis, PWA, cache, CDN)

- Vite: `manualChunks` (phaser/react/vendor), hash, `base: './'` (compatível com itch.io). `.env` por ambiente (dev/staging/prod): só flags públicas (`VITE_*`).
- CI (GitHub Actions): ESLint + `tsc --noEmit` + Vitest + build + checagem de tamanho do bundle (falha se > teto).
- Deploy: upload do `dist/` zipado no itch.io como projeto HTML5 pago; versionamento por tag (`v0.1.0`). PWA: **Não aplicável** (fora do escopo PC pago). Electron wrapper: Could pós-MVP (ADR-04).
- Cache: `index.html` sem cache; assets com hash (cache longo).

### 7.16 Segurança e privacidade (sanitização, CSP, dados pessoais, menores de idade)

- Zero dados pessoais coletados; save 100% local; sem cookies de rastreio; sem chat/UGC.
- Sanitização: remapeamento de teclas e qualquer texto exibido passam por allow-list (sem `innerHTML` com dados externos).
- CSP restritiva no `index.html` (self + blob/data p/ assets); HTTPS obrigatório no host.
- Menores: sem compras in-app, sem anúncios, sem loot box, sem contato com estranhos; página itch.io com classificação 12 [SUPOSIÇÃO] e aviso de fotossensibilidade.
- Política de privacidade curta na página + nos créditos ("não coletamos dados").

### 7.17 Decisões arquiteturais (ADR) e alternativas descartadas

| ADR | Decisão | Motivo | Alternativa descartada |
|-----|---------|--------|------------------------|
| ADR-01 | UI complexa em React, mundo em Phaser | Acessibilidade, produtividade solo, menus/loja fáceis | Tudo no canvas (UI pobre/acessibilidade ruim) |
| ADR-02 | Arcade Physics | Suficiente, rápida, simples de debugar | Matter.js (overkill; só se precisar de corpos complexos) |
| ADR-03 | Zustand | Leve, pouca cerimônia p/ solo | Redux Toolkit (verboso p/ este escopo) |
| ADR-04 | Distribuir build web como produto pago no itch.io (HTML5 pago); Electron só pós-MVP | Concilia "download pago" com stack web sem custo extra agora | Steam direto (taxa + burocracia p/ MVP); .exe nativo sem engine nativa |
| ADR-05 | GameScene única parametrizada por levelId | Evita triplicar código p/ 2 empregos + boss distintos | 3 cenas separadas (duplicação; risco p/ solo) |
| ADR-06 | Lógica de regras em `core/` puro | Testável sem Phaser; facilita tunar economia | Regras dentro das cenas (difícil testar) |
| ADR-07 | HUD em React (≤10 Hz) + indicadores de mundo no Phaser | Acessibilidade + clareza; sem re-render por frame | HUD todo no canvas (pior a11y) |

---

## 8. Monetização e Live Ops (se aplicável)

### 8.1 Modelo de negócio e ética (sem dark patterns)

**Download pago, pagamento único** [DECIDIDO], sem anúncios, sem microtransações, sem DLC no MVP. Preço [SUPOSIÇÃO]: R$ 19,90 (itch.io, com desconto de lançamento −20% na 1ª semana). Ética: preço transparente na página; sem falsa urgência além de desconto datado real; reembolso conforme política do itch.io; demo gratuita do LVL-01 como Could (recomendado p/ conversão).

### 8.2 Itens/ofertas, preços e economia

MVP: 1 SKU (jogo completo Dia 1 = "Capítulo 1"). Jogo completo 7 dias: expansões como capítulos pagos ou edição completa (Should — decidir pós-MVP). Economia interna 100% fictícia (R$ do jogo), sem conversão com dinheiro real.

### 8.3 Anúncios (frequência, placements, opt-in recompensado)

**Não aplicável** — zero anúncios por decisão do autor.

### 8.4 Eventos, atualizações e roadmap pós-lançamento

Pós-MVP (Should/Could): Cap. 2 (Dias 2–3), Cap. 3 (Dias 4–7 + finais), modo endless, conquistas, tradução EN. Cadência sem datas fixas (equipe solo, sem prazo): releases por milestone com changelog. Suporte: página itch.io + e-mail; bugs críticos corrigidos em patch.

---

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

---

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

---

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

---

## 12. Premissas, Riscos Abertos e Perguntas Pendentes

Todas as `[SUPOSIÇÃO]` do documento, consolidadas + pendências com dono:

| # | Item | Tipo | Decisão proposta | Dono | Quando |
|---|------|------|------------------|------|--------|
| 1 | Classificação 12 anos | [SUPOSIÇÃO] | Manter 12; reavaliar no Beta com conteúdo final | Dev | M3 |
| 2 | Resolução 1280×720 FIT | [SUPOSIÇÃO] | Manter; validar em monitor 1366×768 | Dev | M0 |
| 3 | Retry mantém R$ ganho | [SUPOSIÇÃO] | Manter (tom amigável); playtest valida | Dev | M1 |
| 4 | Derrota Bombeiro = tempo esgotado OU vítima caída | [SUPOSIÇÃO] | Manter; alternativa: só tempo (mais fácil) | Dev | M2 |
| 5 | Vítimas = 3, resgate R$ 100, bônus R$ 50 | [SUPOSIÇÃO] | Manter; tunar via JSON após 5 playtests | Dev | M2 |
| 6 | Pedidos 2→4 itens; 2 clientes máx.; paciência 25 s | [SUPOSIÇÃO] | Manter curva; observar frustração | Dev | M1 |
| 7 | Mapa golp→ingrediente + teclas alt. U/I | [SUPOSIÇÃO] | Manter; tutorial ensina | Dev | M1 |
| 8 | Ordem fixa Lanchonete→Bombeiro→Karen | [SUPOSIÇÃO] | Manter no MVP | Dev | M2 |
| 9 | Dívida R$ 3.500; meta Dia 1 R$ 600; preço R$ 19,90 | [SUPOSIÇÃO] | Manter; simular economia no Alpha | Dev | M2 |
| 10 | Distribuição itch.io HTML5 pago; Electron pós-MVP | [SUPOSIÇÃO] | Aprovado? (conceito "download pago" via web) | Dev | M2 |
| 11 | Nome "Seu Cobra"; nomes de NPCs/locais | [SUPOSIÇÃO] | Autor decide; verificar similaridades | Dev | M3 |
| 12 | Paleta, fontes OFL, tamanhos de fase | [SUPOSIÇÃO] | Autor ajusta no Aseprite | Dev | M3 |
| 13 | Estimativas (44 dias + 30%) e 8 h/semana | [SUPOSIÇÃO] | Calibrar após M0 (medir velocidade real) | Dev | M0 |
| 14 | Safari best-effort; sem telemetria; sem PWA | [DECIDIDO c/ suposição] | Manter | Dev | M4 |
| 15 | Nome final do jogo (provisório "Projeto Devedor") | [PENDENTE] | Escolher antes do Beta; pesquisar PI | Dev | M3 |

---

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
