> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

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
