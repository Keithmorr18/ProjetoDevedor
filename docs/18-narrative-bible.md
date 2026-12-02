> 📖 **Projeto Devedor — Documento de Produção** · [← README](../README.md) · Fonte: [GDD §3.6](03-conteudo-do-jogo.md)

# 18. Narrative Bible

> **Objetivo:** personagens, tom e estrutura de história do jogo. Tom: **comédia cotidiana brasileira**, gírias leves, **sem palavrão** (público 14–16), violência cartunesca.

## 18.1 Sinopse

João quer um **PC gamer**, pega empréstimo com o agiota **Seu Cobra** [SUPOSIÇÃO: nome], que impõe juros altos e prazo de **7 dias**. João encara bicos cada vez mais absurdos para juntar **R$ 3.500** até o **DIA DO PAGAMENTO**.

> Tema tratado sem apologia: o agiota é o antagonista; o jogo ensina a **quitar**, não a dever.

## 18.2 Personagens

| Personagem | Arco/Traço | Uso |
|------------|-----------|-----|
| **João** | Otimista atrapalhado; vira o "funcionário lendário" | Protagonista jogável |
| **Seu Cobra** | Antagonista agiota — ameaçador, cômico, **nunca glorificado** | Intro, cobranças, finais |
| **Seu Zé** | Dono da lanchonete; patrão razoável mas stressado | Briefing LVL-01 |
| **Chefona Karen** | Arquétipo da cliente exigente — "Quero falar com o gerente!" | Boss LVL-03 |
| **Clientes** | Figurantes caricatos (neutros → bravos) | LVL-01 |
| **Vítimas** | Pessoas comuns em pânico ("SOCORRO!") | LVL-02 |

## 18.3 Estrutura narrativa — MVP (Dia 1)

| Momento | Conteúdo | Formato |
|---------|----------|---------|
| Intro (4 quadrinhos) | desejo do PC → empréstimo → susto dos juros → "bora trampar" | AST-012, avançar com Enter/clique, pulável |
| Antes de cada emprego | briefing de 1–2 falas (objetivo + tempero) | caixa de texto + retrato pixel |
| Durante | frases curtas de personagem (ex.: Karen no telegraph) | balões/teletipo |
| Pós-Karen | Cobra liga: "Dia 1 pago… faltam 6." | fala de encerramento |
| Jogo completo (Should) | cobrança crescente + múltiplos finais | cutscenes simples |

## 18.4 Roteiro dos quadrinhos (intro — 4 quadros)

| Quadro | Cena | Balão |
|--------|------|-------|
| 1 | João vendo vitrine de PC gamer | "Dá o PC… um dia eu tenho." |
| 2 | Mesa do Cobra; dinheiro na mão | "Sete dias. Três mil e quinhentos." |
| 3 | João vendo os juros na calculadora | "E… quanto que é por dia?!" |
| 4 | João de macacão, punho erguido | "Bora trampar." |

*(textos são rascunho — autor ajusta no M3; ≤ 1 linha por balão)*

## 18.5 Banco de falas — exemplos

| Quando | Falas |
|--------|-------|
| Karen telegraph grito | "QUERO FALAR COM O GERENTE!" |
| Karen fase 2 | "ISSENTO DE ATENDIMENTO!" |
| Cliente servido feliz | "Tá ótimo, campeão!" |
| Cliente virando bravo | "SEM PACIÊNCIA!" |
| Salvar vítima | "SOCORRO! …obrigado!" |
| Cobra pós-dia | "Dia 1 pago… faltam 6." |
| Derrota | "O expediente acabou com você…" |

## 18.6 Regras de escrita

1. Falas de **1–2 linhas**; caixa de texto com retrato pixel art.
2. Sem palavrão, sem duplo sentido pesado (ClassInd 12).
3. Dinheiro sempre em **R$** com formato `R$ X` (Intl pt-BR).
4. Nomes verificados para **similaridade/PI** antes do Beta (§12 item 11/15).
5. Textos entram no `pt-BR.json` quando forem de UI; falas de cena podem ficar em `game/data/dialogs.json`.
