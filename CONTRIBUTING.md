# Contribuindo — Projeto Devedor

Obrigado por interesse no projeto! Este é um jogo de **equipe solo** em fase de pré-produção; contribuições de código, teste e documentação são bem-vindas via **issues** e **pull requests**.

## Antes de começar

1. Leia o [README](README.md) para visão geral.
2. Consulte o [GDD](GDD-Projeto-Devedor.md) — ele é a **fonte da verdade** do design.
3. Decisões de design ficam no [Log de Decisões](docs/24-log-de-decisoes.md); não contradiga decisões marcadas como `[DECIDIDO]` sem abrir uma issue.

## Como contribuir

### Issues

- **Bugs:** inclua passos de reprodução, navegador/SO, resolução e print/vídeo.
- **Sugestões de gameplay:** indique qual mecânica (MEC-###) ou seção do GDD envolve.
- **Assets:** só arte/áudio **autorais** — nada gerado por IA, nada de terceiros sem licença.

### Pull Requests

1. Fork + branch a partir de `main`: `feat/<nome>`, `fix/<nome>`, `docs/<nome>`.
2. Commits convencionais: `feat: …`, `fix: …`, `docs: …`, `test: …`, `chore: …`.
3. PRs de **documentação** devem manter os IDs (MEC/REQ/BKL/TST/…) e marcar mudanças no `CHANGELOG.md`.
4. PRs de **código** precisam passar: `npm run lint`, `tsc --noEmit`, `npm run test`, `npm run build`.
5. Atualize o status no [Plano de Produção](docs/21-plano-de-producao.md) e no [Tracker de Assets](docs/23-tracker-de-assets.md) quando aplicável.

## Padrões de código

| Regra | Detalhe |
|-------|---------|
| TypeScript | `strict: true`; **zero `any`** em eventos/entidades |
| React | UI complexa em React; **nunca** tocar GameObjects do Phaser |
| Phaser | Sem `new` em `update()` (usar pools); unsub em `shutdown/destroy` |
| Dados | Balanceamento/preços **nunca** hardcoded — sempre em `game/data/*.json` |
| Textos | 100% via chaves i18n (`pt-BR.json`); sem string literal na UI |
| Testes | Lógica de regras vive em `src/core/` (puro, testável sem Phaser) |
| Feedback | Golpes devem responder em **< 100 ms** após o input |

## Estrutura de documentação

```text
docs/
├─ 01 … 13   ← capítulos do GDD (design — alterações raras e discutidas)
└─ 14 … 26   ← documentos de produção (atualize o status sempre que mudar)
```

## Código de conduta

Respeito, bom senso e humor do cotidiano. Conteúdo ofensivo, plágio ou uso de assets protegidos serão recusados.

## Dúvidas

Abra uma issue com a tag `pergunta` — ou fale pelo contato da página do projeto.
