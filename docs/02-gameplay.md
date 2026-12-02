> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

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
