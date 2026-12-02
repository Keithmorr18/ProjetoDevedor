# Changelog

Todo o histórico notável deste projeto é documentado neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/),
e este projeto adere a [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [Não lançado]

### Alterado
- **Direção musical:** removido o chiptune como base. Menu agora é **dance music, hip hop e disco** inspirado em *Sonic CD*, com **freestyle vocal gravado pelo dev**; trilhas principais inspiradas em jogos antigos (*EarthBound*, *SGM*, *Earthworm Jim*) instrumentadas via SoundFont **`.sf2`** (render offline → OGG/M4A). Atualiza `docs/06-audio.md` e `docs/16-audio-bible.md`.

### Adicionado
- Estrutura de documentação padrão do projeto em `docs/` (GDD por capítulos + documentos de produção).
- `README.md` na raiz com pitch, stack, roadmap e índice completo da documentação.
- `CONTRIBUTING.md` com guia de contribuição e padrões de código.
- TDD (Arquitetura Técnica), Art Bible, Audio Bible, Level Design, Narrative Bible, Guia de UX/UI.
- Monetização/Negócio, Plano de Produção, Plano de QA, Tracker de Assets.
- Log de Decisões, Registro de Riscos, Checklist de Lançamento.

## [0.1.0] — 2026-11-04

### Adicionado
- **GDD v0.1.0** (rascunho) — `GDD-Projeto-Devedor.md` com 13 seções completas.
- Escopo MVP do Dia 1: LVL-01 Lanchonete, LVL-02 Bombeiro, Loja, LVL-03 Chefona Karen.
- Arquitetura React + Phaser com EventBus tipado (ADR-01 a ADR-07).
- Roadmap M0–M4, backlog de 22 itens (~44 dias ideais + 30% buffer).
- Requisitos funcionais/não funcionais e matriz de rastreabilidade.
- Auditoria interna do GDD: **22/22 ✔** aprovado como rascunho.

---

[Não lançado]: https://github.com/Keithmorr18/ProjetoDevedor/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Keithmorr18/ProjetoDevedor/releases/tag/v0.1.0
