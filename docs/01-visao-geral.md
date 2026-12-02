> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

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
