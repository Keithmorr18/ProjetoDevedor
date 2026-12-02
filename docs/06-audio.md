> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 6. Áudio

### 6.1 Direção sonora e referências

Direção musical principal inspirada em **músicas de jogos antigos** (*EarthBound*, *SGM*, *Earthworm Jim*), com instrumentação amostrada via SoundFont (**`.sf2`**) — **sem presença significativa de chiptune** nos arranjos. Por contexto: menu em **dance music, hip hop e disco** inspirado nas trilhas de *Sonic CD*, com **freestyle vocal gravado pelo dev**; **tensa percussiva** no incêndio; **rockzinho cômico** na Karen. SFX "cartunescos": socos com "thwack", caixa registradora no pagamento, grito de Karen caricato. Tudo **composto/gravado pelo autor** (sem IA) — DAW + SoundFonts `.sf2` + gravações próprias, renderizado **offline** para OGG+M4A (pipeline completo no [Audio Bible §16.5](16-audio-bible.md)).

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
