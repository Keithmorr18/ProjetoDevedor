> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §5.4](05-arte-direcao-visual.md) e [§6.2](06-audio.md)

# 23. Tracker de Assets

> **Objetivo:** painel único de produção de arte e áudio. Status: `⬜ pendente` → `🔨 wip` → `✅ final`. **Prioridade Must bloqueia o MVP.** Origem: 100% autoral (Aseprite/DAW) — sem IA.

## 23.1 Arte — sprites e cenários (Must)

- [ ] **AST-001** `spr_joao_base` — idle/run/jump/fall/hurt/down · 32×64 · 20f
- [ ] **AST-002** `spr_joao_golpes` — soco/chute/upper/voadora · 32×64 · 14f
- [ ] **AST-003** `spr_joao_carry` — idle/run carregando · 32×64 · 10f
- [ ] **AST-004** `spr_cliente_4var` — neutro/feliz/bravo · 32×64 · 12f
- [ ] **AST-005** `spr_vitima` — pânico/carregada · 32×64 · 6f
- [ ] **AST-006** `spr_karen` — walk/ataques/fase2 · 64×96 · 24f
- [ ] **AST-007** `spr_fogo` + fumaça · 32×32 · 8f
- [ ] **AST-008** `tm_lanchonete` — tiles + balcão + decor
- [ ] **AST-009** `tm_predio` — tiles + saída + decor
- [ ] **AST-010** `tm_arena_karen` — tiles + arena
- [ ] **AST-011** `ui_icones` — ingredientes, HP, moeda, timer · 16–32 px
- [ ] **AST-013** `font_pixel` — bitmap + webfont (OFL: Press Start 2P / VT323)

## 23.2 Arte — Should (pode ser rascunho no MVP)

- [ ] **AST-012** `ui_intro_4quadros` — 640×360 cada · 4 imgs
- [ ] **AST-014** `vfx_particulas` — hit, confete, poeira · 8–16 px (ou geradas no código)

## 23.3 Áudio — SFX (Must)

- [ ] SFX-001 soco · [ ] SFX-002 chute · [ ] SFX-003 hurt_joao · [ ] SFX-004 pulo
- [ ] SFX-006 combo_certo · [ ] SFX-007 combo_erro · [ ] SFX-008 cliente_bravo
- [ ] SFX-009 pegar · [ ] SFX-010 salvar · [ ] SFX-011 fogo_dano · [ ] SFX-012 relogio_tick
- [ ] SFX-013 compra · [ ] SFX-014 sem_dinheiro · [ ] SFX-015 karen_grito
- [ ] SFX-016 derrota · [ ] SFX-017 vitoria_dia · [ ] SFX-018 ui_click
- [ ] SFX-005 pedido_novo (Should)

## 23.4 Áudio — músicas

- [ ] BGM-01 menu · [ ] BGM-02 lanchonete · [ ] BGM-03 incendio · [ ] BGM-04 karen · [ ] BGM-05 loja_resultado

## 23.5 Orçamentos

| Recurso | Teto | Atual |
|---------|------|-------|
| Atlas Dia 1 | ≤ 6 MB | — |
| Pacote de assets do Dia 1 | < 10 MB | — |
| Spritesheet por personagem | ≤ 512×512 | — |
| Áudio total (OGG+M4A) | ≤ 4 MB | — |

## 23.6 Próximos passos (ordem sugerida)

1. **Placeholder first** (RSK-01): retângulos coloridos para M0/M1 — não bloquear código.
2. AST-001/002 (João base + golpes) → primeiro sprite final.
3. AST-008 (lanchonete) → Vertical Slice polida.
4. SFX de feedback prioritários (001/002/003/006) para M1.
5. Demais Must antes do M3 (Beta).
