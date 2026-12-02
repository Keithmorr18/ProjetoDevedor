> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §6](06-audio.md)

# 16. Audio Bible

> **Objetivo:** especificação completa do som do jogo. Tudo **autoral** (composição + gravação do dev, sem IA, sem samples de obras protegidas). Status atual: **placeholders (bips) até o Alpha**.

## 16.1 Direção sonora

**Regra geral:** inspiração em **músicas de jogos antigos**, mas **sem presença significativa de chiptune** — a base é instrumentação amostrada via SoundFont (`.sf2`), não síntese 8-bit. Chiptune é **proibido como base** dos arranjos (micro-acentos opcionais < 5% do arranjo; default: não usar).

| Contexto | Estilo | Referências |
|----------|--------|-------------|
| Menu/intro | **Dance music, hip hop e disco**, com **freestyle vocal gravado pelo dev** | trilhas de *Sonic CD* |
| Lanchonete | Energia de jogo clássico (corrida de balcão) via bancos `.sf2` | *EarthBound*, *Earthworm Jim* |
| Incêndio | Percussiva **tensa** via bancos `.sf2` | *EarthBound* (temas tensos) |
| Karen | Rockzinho **cômico** (DAW + `.sf2`) | — |
| Loja/resultado | Variação relaxed do tema do menu | *Sonic CD* (momentos calmos) |
| SFX | Cartunescos: "thwack" de soco, caixa registradora, grito caricado | — |

**Stack de instrumentação:** bancos de instrumentos em arquivos **`.sf2`** (SoundFont2), com amostras inspiradas em *EarthBound*, *SGM* e *Earthworm Jim*. Como o `.sf2` **não roda nativamente no navegador**, a produção é **offline**: MIDI + SoundFont → WAV → OGG/M4A (ver §16.5), mantendo o pipeline de áudio do GDD (§6.2).

## 16.2 SFX — lista de implementação

Formato: **OGG + M4A** (fallback Safari). SFX curtos em **audio sprite**; volumes relativos ao master.

| ID | Nome | Gatilho | Dur. | Vol. | Prioridade | Status |
|----|------|---------|------|------|------------|--------|
| SFX-001 | soco | acerta soco/upper | 0,15 s | 80% | Must | ⬜ pendente |
| SFX-002 | chute | acerta chute/voadora | 0,2 s | 85% | Must | ⬜ pendente |
| SFX-003 | hurt_joao | jogador leva dano | 0,25 s | 85% | Must | ⬜ pendente |
| SFX-004 | pulo | pular | 0,15 s | 50% | Must | ⬜ pendente |
| SFX-005 | pedido_novo | cliente chega | 0,4 s | 60% | Should | ⬜ pendente |
| SFX-006 | combo_certo | ingrediente correto | 0,2 s | 70% | Must | ⬜ pendente |
| SFX-007 | combo_erro | golpe errado no balcão | 0,3 s | 65% | Must | ⬜ pendente |
| SFX-008 | cliente_bravo | paciência zerou | 0,6 s | 80% | Must | ⬜ pendente |
| SFX-009 | pegar | E: pegar pessoa | 0,2 s | 60% | Must | ⬜ pendente |
| SFX-010 | salvar | pessoa salva | 0,7 s | 80% | Must | ⬜ pendente |
| SFX-011 | fogo_dano | dano de fogo (1 s) | 0,3 s | 55% | Must | ⬜ pendente |
| SFX-012 | relogio_tick | últimos 10 s | 0,1 s ×10 | 60% | Must | ⬜ pendente |
| SFX-013 | compra | compra na loja | 0,5 s | 75% | Must | ⬜ pendente |
| SFX-014 | sem_dinheiro | compra falha | 0,3 s | 65% | Must | ⬜ pendente |
| SFX-015 | karen_grito | grito / fase 2 | 0,8 s | 90% | Must | ⬜ pendente |
| SFX-016 | derrota | tela de derrota | 1,2 s | 80% | Must | ⬜ pendente |
| SFX-017 | vitoria_dia | resultado do dia | 1,5 s | 85% | Must | ⬜ pendente |
| SFX-018 | ui_click | botões | 0,08 s | 50% | Must | ⬜ pendente |

## 16.3 Músicas (BGM)

| ID | Nome | Uso | Estilo | Dur. | Loop | Vol. | Status |
|----|------|-----|--------|------|------|------|--------|
| BGM-01 | menu | menu/intro | Dance/hip hop/disco (Sonic CD) **+ freestyle do dev** | ~1:30 | sim | 50% | ⬜ pendente |
| BGM-02 | lanchonete | LVL-01 | Jogo clássico via `.sf2` (EarthBound/Earthworm Jim) | ~2:00 | sim | 55% | ⬜ pendente |
| BGM-03 | incendio | LVL-02 | Tensa percussiva via `.sf2` | ~2:00 | sim | 60% | ⬜ pendente |
| BGM-04 | karen | LVL-03 | Rockzinho cômico | ~2:00 | sim | 65% | ⬜ pendente |
| BGM-05 | loja_resultado | loja/resultado | Relaxed (tema do menu, sem vocal) | ~1:00 | sim | 45% | ⬜ pendente |

## 16.4 Regras de implementação

1. **Desbloqueio:** nenhum áudio antes do gesto no botão "clique para começar" (UI-01).
2. **Ducking:** música −40% nas falas da Karen e nos últimos 10 s de timer.
3. **Polifonia:** máx. 8 SFX simultâneos; golpes com pitch ±8% e throttle de 50 ms.
4. **Prioridade:** SFX de dano sempre por cima da música.
5. **Volumes:** persistidos em `pd_settings_v1` (master/música/sfx).
6. **Equivalência visual:** todo SFX importante tem feedback visual (icon/toast) — acessibilidade.

## 16.5 Pipeline de produção

```text
1. Compor base no DAW/MIDI; gravar o freestyle vocal do dev (BGM-01)
2. Instrumentar com SoundFonts .sf2 (bancos inspirados em EarthBound, SGM, Earthworm Jim)
3. Render OFFLINE: MIDI + .sf2 → WAV (fluidsynth / Sforzando / DAW)
   — nunca tocar .sf2 em runtime no navegador (não suportado)
4. Mixagem + ducking (§16.4); export: OGG (principal) + M4A (fallback)
5. SFX → audio-sprite JSON (offsets/durations)
6. Músicas → streaming (loop)
7. Teste: Chrome, Firefox, Edge (M4A no Safari best-effort)
8. Atualizar status nesta tabela e no Tracker (docs/23)
```

## 16.6 Créditos e licenças

- Som do jogo: **100% autoral** © do autor (composição + freestyle vocal).
- **SoundFonts `.sf2`:** só bancos com licença compatível (CC0/CC-BY/comercial). Amostras **diretas** das trilhas originais de *EarthBound* / *Earthworm Jim* / *Sonic CD* são material de terceiros e exigem avaliação de PI antes do uso — regra do GDD: *nenhum asset de terceiros sem licença verificada*. Preferir bancos autorais ou de licença livre **inspirados** no estilo.
- Amostras futuras: apenas CC0/CC-BY com atribuição em [GDD Apêndices §C](13-apendices.md).
- Nenhum sample de obra protegida. Créditos na tela de créditos e na página itch.io.
