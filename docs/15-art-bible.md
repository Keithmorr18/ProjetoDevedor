> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §5](05-arte-direcao-visual.md)

# 15. Art Bible

> **Objetivo:** única referência de estilo para toda a arte do jogo. 100% **autoral, feita à mão** (Aseprite) — **proibido** asset de terceiros ou gerado por IA.

## 15.1 Identidade visual

- **Estilo:** pixel art com humor — cabeça caricata grande + corpo de proporções realistas (ou inverso em figurantes, ex.: Karen com corpo exagerado).
- **Traço:** contornos escuros 1–2 px; sombra em 2 tons; cores **vibrantes**.
- **Mood:** "desenho animado de bairro" — limpo, legível, engraçado.
- **Violência:** sempre cartunesca — **sem sangue, sem gore**.

## 15.2 Paleta oficial (hex)

| Uso | Cor | Hex |
|-----|-----|-----|
| Pele João | tom médio | `#E8B08A` |
| Uniforme João | azul trabalho | `#2B6CB0` |
| Acento/gorjeta | amarelo moeda | `#F6D55C` |
| Perigo/fogo | laranja | `#F9622C` |
| Perigo/fogo | vermelho | `#D62828` |
| Lanchonete | vermelho | `#C1121F` |
| Lanchonete | amarelo | `#FFBA08` |
| Fundo/UI escura | azul-petróleo | `#1D3557` |
| Texto claro | off-white | `#F1FAEE` |
| Sucesso | verde | `#2BA84A` |

**Regras de cor:** pedido/paciência nunca só por cor (sempre ícone + forma + texto). Modo daltônico: verde/vermelho → azul/laranja.

## 15.3 Especificações técnicas

| Item | Spec |
|------|------|
| Resolução lógica | 1280×720 · `pixelArt: true` · `roundPixels: true` |
| Tiles | 32×32 px |
| Sprite João / clientes | 32×64 px |
| Sprite Karen (boss) | 64×96 px |
| Fogo | 32×32 px animado |
| FPS | idle 8 · run 12 · golpes 14 · fogo 10 |
| Formato | PNG-8/32 · atlas free-tex-packer (JSON Hash) ≤ 2048² |
| Orçamento | atlas Dia 1 ≤ 6 MB · spritesheet ≤ 512×512 |
| Fontes | títulos "Press Start 2P" (OFL) · corpo "VT323" ou "IBM Plex Mono" (OFL) |

## 15.4 Convenções

- **Prefixos:** `spr_` sprites · `tm_` tiles · `ui_` interface · `bg_` fundos · `vfx_` efeitos · `fnt_` fontes.
- **Arquivos:** `snake_case`. Chave de textura = nome do arquivo sem extensão.
- **Frames:** `<ação>_<direção>_<nn>` (ex.: `run_right_03`).
- **Timing:** gravado em `game/data/animations.json` (não hardcoded).

## 15.5 Pipeline de produção

```text
1. Sketch no Aseprite (16 px de altura de cabeça como unidade)
2. Sprite final + paleta oficial
3. Animação nos FPS da §15.3 → export PNG por personagem
4. free-tex-packer → atlas-dia1.png + .json
5. Atualizar [Tracker de Assets](23-tracker-de-assets.md) (wip → final)
6. Teste in-game: legibilidade a 1280×720 e a 1024×576
```

## 15.6 Critérios de aceite por asset

- [ ] Segue paleta oficial (ou paleta documentada aqui)
- [ ] Anima sem "pulo" de frame (contagem correta)
- [ ] Silhueta legível em fundo da fase
- [ ] Sem pixel órfão / semi-transparência acidental
- [ ] Status atualizado no tracker

## 15.7 Referências de humor (só inspiração — nunca copiar)

- Caricaturas de bairro e charges brasileiras (exagero físico, expressões).
- Pixel art de beat 'em up 16-bit (proporção de personagem, leitura em movimento).

> **PI:** referências são de estilo/mecânica. Nada de personagens, cenários ou animações de obras de terceiros.
