> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §10.5](10-qualidade-testes-lancamento.md)

# 26. Checklist de Lançamento (M4)

> **Objetivo:** gate final antes de publicar no itch.io. Tudo precisa estar ✅. Base: GDD §10.5.

## 26.1 Produto e QA

- [ ] Build prod testada do zero (cache limpo) em Chrome, Edge, Firefox (+ Safari best-effort)
- [ ] E2E Playwright verde (fluxo Dia 1 completo)
- [ ] Crash-free ≥ 99% em 50 sessões de QA
- [ ] FPS médio ≥ 55 em PC médio (i3/8 GB/integrada)
- [ ] Nenhum bug crítico (trava, save perdido, áudio antes do gesto)
- [ ] Playtests M3 concluídos (5 jovens; tutorial ≥ 85%, diversão ≥ 4,0)
- [ ] Acessibilidade: checklist do [Guia de UX §19.5](19-guia-ux-ui.md) manual OK
- [ ] Classificação indicativa reavaliada com conteúdo final (12 anos) [SUPOSIÇÃO→confirmar]
- [ ] Economia validada (meta Dia 1 alcançável nos playtests)

## 26.2 Conteúdo e arte

- [ ] Todos os AST Must em `✅ final` no [Tracker](23-tracker-de-assets.md)
- [ ] Todos os SFX/BGM Must prontos (OGG + M4A)
- [ ] Intro (4 quadrinhos) no ar (ou rascunho aprovado)
- [ ] Créditos atualizados (autor, ferramentas, fontes OFL, libs MIT)

## 26.3 Página itch.io

- [ ] Nome final do jogo decidido + **pesquisa de similaridade/PI** feita
- [ ] Capa 630×500 px
- [ ] 5+ GIFs/screenshots de gameplay
- [ ] Descrição PT-BR (pitch, recursos, controles, requisitos)
- [ ] Preço R$ 19,90 [SUPOSIÇÃO] com desconto de lançamento −20% (1ª semana)
- [ ] Classificação 12 anos + aviso de fotossensibilidade
- [ ] Demo do LVL-01 (Could — recomendada para conversão)

## 26.4 Legal, técnico e privacidade

- [ ] `index.html` com CSP restritiva; sem rastreadores
- [ ] OG tags + favicon + título/descrição
- [ ] Política de privacidade ("não coletamos dados")
- [ ] Termos simples de uso + política de reembolso (itch.io)
- [ ] Licenças conferidas: nenhum asset de terceiros sem verificação (GDD §C)
- [ ] `base: './'` no Vite (compatível itch.io); chunks ok; gzip/brotli

## 26.5 Publicação

- [ ] Changelog v1.0.0 preenchido ([CHANGELOG.md](../CHANGELOG.md))
- [ ] Tag git `v1.0.0` criada
- [ ] Backup do `dist/` + saves de teste limpos
- [ ] GIF de gameplay no topo da página (ou trailer ≤ 60 s — Could)
- [ ] Primeira semana monitorada (reviews, bugs, conversão)
