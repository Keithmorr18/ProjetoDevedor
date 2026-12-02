> 📖 **Projeto Devedor · GDD v0.1.0** — [← Voltar ao sumário](../README.md)

## 7. Arquitetura Técnica (React + Phaser)

### 7.1 Visão de arquitetura (diagrama Mermaid: React Shell ↔ EventBus ↔ Phaser Game)

```mermaid
flowchart LR
    subgraph React["React Shell (UI)"]
        A[App + Router de telas]
        B[HUD / Menus / Loja / Config]
        C[Store Zustand: saldo, HP, timer, settings]
        D[Services: save, i18n, audio-prefs]
    end
    subgraph Phaser["Phaser Game (Canvas)"]
        E[Boot / Preload]
        F[GameScene: mundo, física, inimigos]
        G[Systems: Combat, Orders, Rescue, Fire, Boss, Spawner]
        H[Audio System: SFX/BGM]
    end
    B <-->|EventBus tipado| F
    C <-->|EventBus ≤10Hz| F
    D <-->|save/load| C
    A -->|monta/desmonta| E
```

Regra: React nunca toca GameObjects; Phaser nunca importa componentes React. Comunicação só via `EventBus` + `registry` + serviços TS.

### 7.2 Stack e versões (com justificativa)

| Camada | Escolha [SUPOSIÇÃO de versão exata] | Por quê |
|--------|--------------------------------------|---------|
| Linguagem | TypeScript 5.x strict | Segurança de tipos em eventos, entidades e balanceamento |
| Build | Vite 6.x | HMR rápido, code-splitting, base path p/ itch.io |
| UI | React 18+ | Menus, HUD acessível, loja, config |
| Engine | Phaser 3.80+ (estável) | Madura, Arcade Physics, tilemap, áudio; Phaser 4 só se validado depois |
| Estado UI | Zustand 5.x | Leve, ideal p/ dev solo; menos boilerplate que Redux |
| Estilo | Tailwind CSS 3.x | Velocidade em menus/HUD; escopo só na UI React |
| Física | Arcade Physics (nativa) | Suficiente p/ platformer/beat'em up; performática |
| Assets | Tiled (.tmj), Aseprite (autor), free-tex-packer | Pipeline simples e gratuito |
| Testes | Vitest + Testing Library; Playwright E2E | Lógica pura testável; E2E no fluxo principal |
| Deploy | itch.io (HTML5 pago) | Casa natural de jogo PC indie pago em web; sem backend |

### 7.3 Estrutura de pastas do projeto

```text
src/
├─ main.tsx / App.tsx
├─ game/
│  ├─ PhaserGame.tsx      # monta/desmonta Phaser.Game (StrictMode-safe)
│  ├─ config.ts           # GameConfig: 1280x720, FIT, pixelArt, arcade
│  ├─ EventBus.ts         # emissor tipado (contrato §7.5)
│  ├─ scenes/             # Boot, Preload, Game, UIScene?, GameOver(mínimo; telas em React)
│  ├─ entities/           # Player, Client, Victim, Fire, Karen, Projectile
│  ├─ systems/            # Combat, Orders, Rescue, Spawner, Boss, AudioSys, TimerSys
│  ├─ state-machines/     # PlayerFSM, ClientFSM, KarenFSM
│  ├─ data/               # balance.json, orders.json, levels.json, input.json, animations.json
│  └─ constants/          # assets.ts, events.ts, layers.ts, depths.ts
├─ core/                  # puro: money.ts, combos.ts, rescue.ts, debt.ts, rng.ts (testável)
├─ ui/screens/            # Menu, Briefing, Shop, Result, Defeat, Config, HowTo, Credits, Intro
├─ ui/components/         # HUD, Bars, Buttons, Sliders, Dialog
├─ ui/hooks/              # useGameEvents, useHUD (throttle 10 Hz)
├─ store/                 # useStore.ts (Zustand)
├─ services/              # save.ts, i18n/, audio-prefs.ts
├─ types/                 # shared types
└─ assets/ (ou public/assets/) # images/, atlases/, audio/, tilemaps/, fonts/
```

### 7.4 Cenas Phaser (Boot, Preload, MainMenu, Game, UI overlay, GameOver) e responsabilidades

| Cena | Responsabilidade |
|------|------------------|
| BootScene | Config mínima, carrega assets do loading, detecta desktop, `?debug=1` |
| PreloadScene | Carrega pacotes do Dia 1 (atlas, tilemaps, áudio sprite), barra de progresso, emite `scene:ready` |
| GameScene (parametrizada por `levelId`) | Mundo, entidades, sistemas, colisões, câmera, timers; 1 instância reutilizada por LVL-01/02/03 com `data` diferente (reduz duplicação — essencial p/ 2 empregos distintos) |
| UIScene (opcional, `launch` paralela) | Textos flutuantes no canvas ("+R$ 100") e indicadores de mundo; HUD principal fica no React |
| — (telas em React) | Menu, loja, pausa, resultado, derrota, créditos: 100% React sobre o canvas |

Fluxo: `Boot → Preload → (React assume menus) → Game {levelId} → resultado (React) → Game {próximo} …`. `scene.restart({levelId})` no retry; `scene.stop` ao sair pro menu.

### 7.5 Ponte React ↔ Phaser: contrato de eventos (tabela tipada: nome, payload, origem, destino)

```ts
// game/EventBus.ts
export type GameEvents = {
  'scene:ready': { key: string };
  'game:hud': { hp: number; hpMax: number; money: number; timeLeft: number; objective: string };
  'game:order': { clientId: number; items: string[]; progress: number };
  'game:rescue': { saved: number; total: number };
  'game:boss': { hp: number; max: number; phase: 1 | 2 };
  'game:toast': { text: string };
  'game:level-end': { win: boolean; reason: string; earned: number };
  'game:over': { win: boolean };
  'ui:pause': { paused: boolean };
  'ui:retry': { levelId: string };
  'ui:quit-to-menu': Record<string, never>;
  'ui:settings-changed': { master: number; music: number; sfx: number; reducedMotion: boolean };
  'ui:shop-bought': { itemId: string };
};
```

| EVT ID | Nome | Payload | Origem → Destino | Frequência |
|--------|------|---------|------------------|------------|
| EVT-001 | scene:ready | { key } | Phaser → React | 1×/cena |
| EVT-002 | game:hud | { hp, hpMax, money, timeLeft, objective } | Phaser → React | ≤ 10 Hz ou sob mudança |
| EVT-003 | game:order | { clientId, items, progress } | Phaser → React | Sob mudança |
| EVT-004 | game:rescue | { saved, total } | Phaser → React | Sob mudança |
| EVT-005 | game:boss | { hp, max, phase } | Phaser → React | Sob mudança |
| EVT-006 | game:toast | { text } | Phaser → React | Evento |
| EVT-007 | game:level-end | { win, reason, earned } | Phaser → React | 1×/emprego |
| EVT-008 | ui:pause | { paused } | React → Phaser | Evento |
| EVT-009 | ui:retry | { levelId } | React → Phaser | Evento |
| EVT-010 | ui:quit-to-menu | {} | React → Phaser | Evento |
| EVT-011 | ui:settings-changed | { master, music, sfx, reducedMotion } | React → Phaser | Sob mudança |
| EVT-012 | player:jump (interno Phaser) | {} | Phaser interno | — |

Regras: unsub em `shutdown/destroy`; nunca guardar GameObject no estado React; throttle de alta frequência.

### 7.6 Gerenciamento de estado (o que vive em React, em Phaser, em registry, em storage)

| Dono | Dados | Exemplos |
|------|-------|----------|
| React (Zustand) | Estado de UI serializável | hp, money, timeLeft, objective, pedidos p/ HUD, boss HP, tela atual, settings |
| Phaser (cena/sistemas) | Estado efêmero de simulação | posições, velocidades, FSMs, timers, colisões, partículas |
| registry | Flags cross-cena da sessão | levelId, buffs ativos (café/luva), upgrades do dia |
| localStorage | Persistente | settings (`pd_settings_v1`), progresso (`pd_save_v1`: dia, saldo, melhor resultado), flags (viu intro, viu aviso foto) |

### 7.7 Entidades e padrões (Component/ECS leve, Object Pooling, State Machine, Command, Observer)

- **FSM** para Player, Cliente (waiting→served/angry→chase→attack), Vítima e Karen (fase 1/2) — tabelas em §3.1–3.2.
- **Object Pooling** via `Phaser.GameObjects.Group` (maxSize) para: projéteis do grito, clientes, partículas de dano, pickups de gorjeta. Sem `new` em `update()`.
- **Data-driven**: dano, HP, timers, pedidos e preços em `game/data/*.json`; cenas lêem dados, nunca valores fixos.
- **Lógica pura em `core/`**: `combos.ts` (sequência ingrediente→golpe), `rescue.ts` (regras de resgate), `money.ts` (saldo/loja), `debt.ts` (meta/quitamento). Phaser consome; Vitest testa sem Phaser.
- **Command/Input mapping**: ações abstratas → teclas (remapeável). **Observer**: EventBus.

### 7.8 Pipeline de assets (carregamento, atlas, cache, lazy-loading, versionamento)

1. Autor desenha no Aseprite → exporta PNG por personagem/tileset.
2. `free-tex-packer` gera atlas (`atlas-dia1.png + .json`) ≤ 2048²; áudio: WAV→OGG+M4A; `audio-sprite` p/ SFX.
3. Tiled: mapas `lvl_lanchonete.tmj`, `lvl_predio.tmj`, `lvl_arena.tmj` + tilesets; validação de camadas nomeadas.
4. Preload carrega pacote do Dia 1 (MVP: tudo de uma vez, < 10 MB); `Should`: pacotes por dia (lazy).
5. Versionamento: hash do Vite nos arquivos; `?v=` nos JSONs de dados; pasta `public/assets/` com subpastas por tipo.

### 7.9 Persistência e save (localStorage/IndexedDB/nuvem), versionamento e migração do save

```ts
type SaveV1 = { version: 1; updatedAt: string; seenIntro: boolean;
  progress: { day: 1; levelIndex: number; money: number; buffs: string[] };
  best: { day1Money: number; day1Cleared: boolean };
  settings: { master: number; music: number; sfx: number; keys: Record<string,string>; quality: 'high'|'low'; reducedMotion: boolean; bigFont: boolean } };
```

- Só `localStorage` no MVP (leve). Migração: `migrate(save) → SaveVn` com fallback seguro (save corrompido = novo jogo + toast, sem crash). Sem nuvem (Won't no MVP).

### 7.10 Escala, resolução e responsividade (Scale Manager, DPR, safe-area mobile)

- `Scale.FIT + CENTER_BOTH`, 1280×720; fundo letterbox estilizado (cor sólida + padrão sutil).
- DPR limitado a 2 (desktop) e 1 em qualidade baixa. `resize` recalcula HUD React (CSS, não re-render por frame).
- Pausa automática em `visibilitychange` / blur. `Esc`/`P` pausa. Fullscreen opcional (F11 nativo + botão). Mobile/safe-area: **Não aplicável** (PC only) — registrado.

### 7.11 Performance: orçamento (FPS, draw calls, memória, tamanho do bundle, tempo de carga)

| Métrica (desktop) | Meta MVP |
|---|---|
| FPS | 60 estáveis em PC médio (i3/8 GB/integrada) |
| TTI (1ª interação) | < 3 s em banda larga |
| Bundle JS inicial (gzip, sem Phaser) | < 500 KB |
| Phaser em chunk separado (manualChunks) | Sim |
| Assets Dia 1 | < 10 MB |
| Memória texturas | < 256 MB |
| Draw calls/frame | < 100 |
| Objetos ativos de física | < 200 (pools limitados) |
| Partículas ativas | ≤ 60 |

Técnicas: atlas, pooling, culling (`tilemap.cullPadding`, `setVisible` fora da câmera), throttle HUD, áudio sprite, compressão gzip/brotli no host, WebP na UI.

### 7.12 Backend e serviços (opcional): endpoints, autenticação, anti-cheat básico, LGPD

**Não aplicável no MVP** — jogo single-player local, sem login/ranking/economia online. Página itch.io é a "loja" (checkout do próprio itch.io). Se um dia houver ranking: avaliar Supabase + validação mínima + consentimento (Should distante).

### 7.13 Telemetria e analytics (eventos, funis, privacidade/consentimento)

MVP: **sem telemetria** (zero rastreamento; adequado ao público jovem e à LGPD). Playtests com formulário manual (§10.3). Pós-MVP (Could, com opt-in explícito): eventos locais anonimizados (conclusão de tutorial, morte por emprego, tempo de sessão) via serviço próprio sem ID pessoal.

### 7.14 Estratégia de testes (unitários, integração, E2E, playtest, dispositivos)

| Camada | Ferramenta | Alvos |
|--------|-----------|-------|
| Unitário | Vitest | `core/`: combos, resgate, dinheiro, dívida, timers; FSMs puras |
| Componente | Testing Library | Loja (compra/saldo), HUD (formatação), config (remapeamento) |
| E2E | Playwright | Menu→Briefing→LVL-01→Loja→LVL-02→Karen→Resultado; pausa/retry; save/load |
| Manual/QA | Checklist §10.2 | Todas as MECs + matriz de navegadores |
| Debug | `?debug=1` | Overlay FPS, hitboxes arcade, cheats (HP infinito, pular fase, +R$), seed |
| Playtest | 5+ jovens 14–16 por milestone | Roteiro §10.3 |

### 7.15 Build, CI/CD e deploy (ambientes, variáveis, PWA, cache, CDN)

- Vite: `manualChunks` (phaser/react/vendor), hash, `base: './'` (compatível com itch.io). `.env` por ambiente (dev/staging/prod): só flags públicas (`VITE_*`).
- CI (GitHub Actions): ESLint + `tsc --noEmit` + Vitest + build + checagem de tamanho do bundle (falha se > teto).
- Deploy: upload do `dist/` zipado no itch.io como projeto HTML5 pago; versionamento por tag (`v0.1.0`). PWA: **Não aplicável** (fora do escopo PC pago). Electron wrapper: Could pós-MVP (ADR-04).
- Cache: `index.html` sem cache; assets com hash (cache longo).

### 7.16 Segurança e privacidade (sanitização, CSP, dados pessoais, menores de idade)

- Zero dados pessoais coletados; save 100% local; sem cookies de rastreio; sem chat/UGC.
- Sanitização: remapeamento de teclas e qualquer texto exibido passam por allow-list (sem `innerHTML` com dados externos).
- CSP restritiva no `index.html` (self + blob/data p/ assets); HTTPS obrigatório no host.
- Menores: sem compras in-app, sem anúncios, sem loot box, sem contato com estranhos; página itch.io com classificação 12 [SUPOSIÇÃO] e aviso de fotossensibilidade.
- Política de privacidade curta na página + nos créditos ("não coletamos dados").

### 7.17 Decisões arquiteturais (ADR) e alternativas descartadas

| ADR | Decisão | Motivo | Alternativa descartada |
|-----|---------|--------|------------------------|
| ADR-01 | UI complexa em React, mundo em Phaser | Acessibilidade, produtividade solo, menus/loja fáceis | Tudo no canvas (UI pobre/acessibilidade ruim) |
| ADR-02 | Arcade Physics | Suficiente, rápida, simples de debugar | Matter.js (overkill; só se precisar de corpos complexos) |
| ADR-03 | Zustand | Leve, pouca cerimônia p/ solo | Redux Toolkit (verboso p/ este escopo) |
| ADR-04 | Distribuir build web como produto pago no itch.io (HTML5 pago); Electron só pós-MVP | Concilia "download pago" com stack web sem custo extra agora | Steam direto (taxa + burocracia p/ MVP); .exe nativo sem engine nativa |
| ADR-05 | GameScene única parametrizada por levelId | Evita triplicar código p/ 2 empregos + boss distintos | 3 cenas separadas (duplicação; risco p/ solo) |
| ADR-06 | Lógica de regras em `core/` puro | Testável sem Phaser; facilita tunar economia | Regras dentro das cenas (difícil testar) |
| ADR-07 | HUD em React (≤10 Hz) + indicadores de mundo no Phaser | Acessibilidade + clareza; sem re-render por frame | HUD todo no canvas (pior a11y) |
