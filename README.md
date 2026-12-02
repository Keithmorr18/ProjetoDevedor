# Projeto Devedor

> **Beat 'em up + platformer 2D** sobre trabalho, dívida e educação financeira — feito em **React + Phaser**.

`Status: Pré-produção (GDD v0.1.0)` · `Plataforma: PC — build web HTML5 no itch.io` · `Público: 14–16 anos` · `Idioma: PT-BR`

João deve **R$ 3.500** a um agiota e tem **7 dias** para pagar. A cada dia, encare empregos que viram fases de luta: monte lanches no soco, salve pessoas do incêndio e sobreviva a clientes irritados. Junte o dinheiro e quite a dívida antes do **DIA DO PAGAMENTO**.

---

## Sobre o jogo

| | |
|---|---|
| **Gênero** | Beat 'em up (estilo *Streets of Rage*) + platformer (estilo *Dan the Man*) |
| **Pilares** | 1) Trampo é luta · 2) Humor do cotidiano · 3) Dívida no relógio · 4) Justo e ensinável |
| **USP** | Empregos como fases com regras próprias; progressão em R$ com prazo fixo de 7 dias; chefes do cotidiano (Karen) |
| **Escopo MVP** | Dia 1: Lanchonete → Loja → Bombeiro → Loja → Chefona Karen |
| **Classificação** | 12 anos (ClassInd, `[SUPOSIÇÃO]` a reavaliar no Beta) |
| **Monetização** | Download pago único, sem anúncios/microtransações |

> **PI:** nenhuma arte, nome, personagem ou música de terceiros será copiada. Referências são mecânicas/gênero, não conteúdo.

---

## Stack técnica

| Camada | Tecnologia |
|--------|-----------|
| Linguagem | TypeScript 5.x (strict) |
| Build | Vite 6.x |
| UI (menus/HUD) | React 18 + Tailwind CSS + Zustand |
| Motor (mundo/jogo) | Phaser 3 (Arcade Physics) |
| Comunicação | EventBus tipado (≤ 10 Hz no HUD) |
| Testes | Vitest + Testing Library + Playwright (E2E) |
| Ferramentas | Tiled (tilemaps), Aseprite (arte autoral), free-tex-packer (atlas) |
| Deploy | itch.io (HTML5 pago) — Electron pós-MVP (ADR-04) |

---

## Roadmap (esforço relativo — sem prazo fixo)

| Milestone | Conteúdo | Status |
|-----------|----------|--------|
| **M0** Protótipo | Mover/pular/soco/chute + 1 arena, placeholders | ⬜ Planejado |
| **M1** Vertical Slice | LVL-01 Lanchonete completa + HUD + tutorial | ⬜ Planejado |
| **M2** Alpha (MVP) | LVL-02, Loja, Karen, telas React, save, config | ⬜ Planejado |
| **M3** Beta | Arte/áudio finais, acessibilidade, 5 playtests | ⬜ Planejado |
| **M4** Release | Página itch.io, QA final, build prod | ⬜ Planejado |

Detalhes: [docs/21-plano-de-producao.md](docs/21-plano-de-producao.md)

---

## Estrutura do repositório

```text
.
├─ README.md                          ← este arquivo
├─ GDD-Projeto-Devedor.md             ← GDD completo (documento-fonte original)
├─ CHANGELOG.md                       ← histórico de versões
├─ CONTRIBUTING.md                    ← guia de contribuição
└─ docs/
   ├─ 01 … 13                         ← GDD dividido em capítulos
   └─ 14 … 26                         ← documentos padrão de produção do jogo
```

---

## Documentação

### 📕 GDD — Game Design Document (capítulos)

| # | Documento | Conteúdo |
|---|-----------|----------|
| 0 | [GDD-Projeto-Devedor.md](GDD-Projeto-Devedor.md) | Documento-fonte completo (13 seções) |
| 1 | [Visão Geral](docs/01-visao-geral.md) | Pitch, pilares, USP, referências, escopo MoSCoW |
| 2 | [Gameplay](docs/02-gameplay.md) | Core loop, mecânicas, controles, física, economia |
| 3 | [Conteúdo do Jogo](docs/03-conteudo-do-jogo.md) | Personagens, inimigos, itens, níveis, narrativa |
| 4 | [Interface e Experiência](docs/04-interface-ux-ui.md) | Telas, HUD, config, acessibilidade, i18n |
| 5 | [Arte e Direção Visual](docs/05-arte-direcao-visual.md) | Estilo, paleta, specs, lista de assets |
| 6 | [Áudio](docs/06-audio.md) | SFX/BGM, mixagem, licenças |
| 7 | [Arquitetura Técnica](docs/07-arquitetura-tecnica.md) | React + Phaser, EventBus, testes, ADRs |
| 8 | [Monetização e Live Ops](docs/08-monetizacao-live-ops.md) | Preço, ética, roadmap pós-lançamento |
| 9 | [Produção e Gestão](docs/09-producao-gestao.md) | Roadmap, backlog, riscos, orçamento |
| 10 | [Qualidade e Lançamento](docs/10-qualidade-testes-lancamento.md) | QA, testes, playtest, KPIs |
| 11 | [Requisitos Consolidados](docs/11-requisitos-consolidados.md) | REQ-F/NF + rastreabilidade |
| 12 | [Premissas e Pendências](docs/12-premissas-riscos-perguntas.md) | 15 suposições abertas com dono |
| 13 | [Apêndices](docs/13-apendices.md) | Glossário, referências, auditoria |

### 🛠️ Documentos padrão de produção (working docs)

| # | Documento | Uso |
|---|-----------|-----|
| 14 | [TDD — Arquitetura Técnica](docs/14-tdd-arquitetura-tecnica.md) | Especificação implementável: módulos, padrões, CI |
| 15 | [Art Bible](docs/15-art-bible.md) | Manual do artista: estilo, paleta, sprites, pipeline |
| 16 | [Audio Bible](docs/16-audio-bible.md) | Especificação sonora: SFX/BGM, mixagem, implementação |
| 17 | [Level Design](docs/17-level-design.md) | Designs detalhados de LVL-01/02/03 |
| 18 | [Narrative Bible](docs/18-narrative-bible.md) | Personagens, arcos, roteiro dos quadrinhos, diálogos |
| 19 | [Guia de UX/UI](docs/19-guia-ux-ui.md) | Specs tela a tela com estados e transições |
| 20 | [Monetização e Negócio](docs/20-monetizacao-negocio.md) | Preço, página itch.io, cenários de receita |
| 21 | [Plano de Produção](docs/21-plano-de-producao.md) | Milestones, backlog com status, capacidade |
| 22 | [Plano de QA](docs/22-plano-de-qa.md) | Matriz de testes, casos TST, protocolo de playtest |
| 23 | [Tracker de Assets](docs/23-tracker-de-assets.md) | Checklist de produção de arte/áudio |
| 24 | [Log de Decisões](docs/24-log-de-decisoes.md) | ADRs + decisões abertas para fechar |
| 25 | [Registro de Riscos](docs/25-registro-de-riscos.md) | Riscos vivos com monitoramento |
| 26 | [Checklist de Lançamento](docs/26-checklist-de-lancamento.md) | Tarefas do M4 para ir ao ar |

---

## Como rodar (em breve)

O código ainda não foi iniciado — o projeto está em **pré-produção**. Após o milestone **M0**:

```bash
git clone https://github.com/Keithmorr18/ProjetoDevedor.git
cd ProjetoDevedor
npm install
npm run dev      # ambiente de desenvolvimento
npm run build    # build de produção (dist/)
npm run test     # testes (Vitest + Playwright)
```

---

## Contribuindo

Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Projeto de equipe solo; issues e sugestões são bem-vindas — decisões de design ficam registradas em [docs/24-log-de-decisoes.md](docs/24-log-de-decisoes.md).

## Propriedade intelectual

Todos os assets (arte, áudio, texto) são **autorais e feitos à mão** — sem conteúdo gerado por IA. Nenhum asset de terceiros sem licença verificada. Fontes de terceiros seguem SIL OFL / MIT (ver [docs/13-apendices.md](docs/13-apendices.md) — §C).

## Autor

**[@Keithmorr18](https://github.com/Keithmorr18)** — dev solo (código, design, arte e áudio).
