> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §8](08-monetizacao-live-ops.md)

# 20. Monetização e Negócio

> **Objetivo:** plano de receita e regras éticas do projeto. Sem dark patterns, sem anúncios, sem microtransações.

## 20.1 Modelo

| Campo | Definição |
|-------|-----------|
| Modelo | **Download pago, pagamento único** [DECIDIDO] |
| Plataforma MVP | itch.io — HTML5 pago (ver ADR-04 / [Log de Decisões](24-log-de-decisoes.md) D1) |
| Preço | **R$ 19,90** [SUPOSIÇÃO] com −20% na 1ª semana |
| SKU MVP | 1 × "Projeto Devedor — Capítulo 1" (Dia 1 completo) |
| Anúncios/IAP | **Não aplicável** — proibido |
| Economia interna | R$ fictício, sem conversão com dinheiro real |

## 20.2 Regras éticas (no dark patterns)

- Preço transparente na página; desconto apenas com data real.
- Reembolso conforme política do itch.io; contato de suporte visível.
- Sem falsa urgência, sem loot box, sem compra embutida.
- Público 14–16 anos: **zero** anúncios, **zero** dados coletados (LGPD).

## 20.3 Conteúdo da página itch.io (M4)

| Item | Spec |
|------|------|
| Título | nome final (pendente — ver §12 item 15) |
| Capa | 630×500 px |
| Mídia | 5+ GIFs/screenshots de gameplay + trailer ≤ 60 s (Could) |
| Descrição | PT-BR: pitch, recursos, controles, requisitos |
| Classificação | 12 anos + aviso de fotossensibilidade |
| Preço | R$ 19,90 (lançamento −20%) |
| Demo (Could) | LVL-01 gratuito para conversão |
| Privacidade | "não coletamos dados" + licenças (OFL/MIT) |

## 20.4 Cenários de receita (back-of-envelope — validar pós-lançamento)

| Cenário | Unidades (Cap. 1) | Receita bruta* |
|---------|-------------------|----------------|
| Conservador | 50 | ≈ R$ 745 |
| Esperado | 200 | ≈ R$ 2.985 |
| Otimista | 1.000 | ≈ R$ 14.925 |

\* Líquido de taxa do itch.io (rev share configurável pelo autor) e impostos — não incluído. **Não há meta de receita no MVP** — o objetivo é validar o conceito.

## 20.5 Roadmap de receita pós-MVP

| Fase | Ação | Prioridade |
|------|------|-----------|
| Pós-M4 | Cap. 2 (Dias 2–3) e Cap. 3 (Dias 4–7 + finais) como expansões ou edição completa | Should |
| Pós-lançamento | Modo endless, conquistas, tradução EN | Could |
| Decidir em M2 | Electron wrapper (.exe) — ver D1 no Log de Decisões | pendente |
| Nunca | Ads, IAP, dados de usuário | Won't |
