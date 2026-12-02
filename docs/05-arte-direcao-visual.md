> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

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
