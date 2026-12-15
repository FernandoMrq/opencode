# FBR-117 · Execução da limpeza remota (dev)

- Card: FBR-117 — [Normatização] opencode: commit, merge e limpeza de branches
- Data da execução: 2026-12-15 (UTC)
- Executor: dev, sob a exceção pontual ao `STANDARDS.md` §5/§11 autorizada pelo dono em 2026-11-21 ([FBR-239], `ed5e0a02`: **"Autorizo um dev (exceção ao §5)"**), restrita ao FBR-117.
- Escopo: decisões do dono de 2026-11-17 ([FBR-185]) — apagar os 626 branches comprovados como espelhos (mesmo nome e SHA do upstream) e `production` pela regra de ancestralidade do `dev`; dos 13 branches só do fork, manter os não mesclados em `dev` e reportar como pendentes; `master` local preservado.
- Repositório: `/home/fernando/@me/opencode` (operação in-place no branch `dev`, sem branch `factory/*`).
- Remotes:
  - `origin` = `https://github.com/FernandoMrq/opencode.git` (fork público). O `pushurl` local permanece `DISABLED-public-fork-never-push` (configuração não alterada); o push desta execução usou URL HTTPS explícita com credencial do `gh`, sob a exceção acima. SSH para `github.com` não autentica neste runtime Linux (`Permission denied (publickey)`).
  - `private` = `https://github.com/FernandoMrq/opencode-local.git` (espelho privado do dono; já tinha só `dev` + tag `archive/master`).

## Estado inicial (2026-12-15T18:33Z)

- Local: `dev` = `fa8e378101e10aa26fa74b1756bedbb0e56d0ca1` (= `private/dev`), árvore limpa; `origin/dev` = `10b6672be1dae17267e85bffb1c14992a60c19c8`.
- Fork `origin`: **641 heads**; tags `archive/*` no remoto: 0.
- Upstream `https://github.com/anomalyco/opencode.git` (ex-`sst/opencode`): **3373 heads** na leitura inicial; oscilou durante a execução (3376 → 3375), por isso a prova foi refeita a cada lote.
- Classificação contra o upstream fresco e o `dev` local:
  - 626 espelhos (nome + SHA iguais ao upstream; 19 deles também são ancestrais do `dev`);
  - `production` (`10b6672be`) é ancestral do `dev` (no upstream o mesmo nome aponta para `0a611e9a`, então não é espelho);
  - 13 fork-only, **nenhum ancestral do `dev`** → 0 elegíveis a tag `archive/*`;
  - 0 divergentes ou fora do inventário; 0 objetos faltando no repositório local.
  - Total elegível à exclusão: **627** (626 espelhos + `production`).

## Push do `dev`

- `git push https://github.com/FernandoMrq/opencode.git dev:refs/heads/dev` → `10b6672be..fa8e37810  dev -> dev` (fast-forward), imediatamente antes do lote 1.
- O commit de evidência desta execução foi adicionado depois ao `dev` e publicado em `origin/dev` e `private/dev` (mesmo SHA nos dois remotes; ver comentário do card).

## Exclusão em lotes (T3)

Cada lote refez `git ls-remote --heads` do fork **e** do upstream; só foram apagados os refs que ainda satisfaziam a prova naquele instante (espelho nome+SHA ou `production` ancestral do `dev`), passando `refs/heads/<branch>` completos com `--delete --force-with-lease=refs/heads/<branch>:<sha>`. Lote de 50 branches (último com 27).

| Lote | Início (UTC) | Heads fork antes | Heads upstream antes | Provados e apagados | Mantidos (prova falhou) | Ausentes | push exit |
|---|---|---|---|---|---|---|---|
| 1 | 18:36:26Z | 641 | 3376 | 50 | 0 | 0 | 0 |
| 2 | 18:37:00Z | 591 | 3376 | 50 | 0 | 0 | 0 |
| 3 | 18:37:06Z | 541 | 3376 | 50 | 0 | 0 | 0 |
| 4 | 18:37:12Z | 491 | 3376 | 50 | 0 | 0 | 0 |
| 5 | 18:37:18Z | 441 | 3376 | 50 | 0 | 0 | 0 |
| 6 | 18:37:24Z | 391 | 3376 | 50 | 0 | 0 | 0 |
| 7 | 18:37:30Z | 341 | 3376 | 50 | 0 | 0 | 0 |
| 8 | 18:37:36Z | 291 | 3376 | 50 | 0 | 0 | 0 |
| 9 | 18:37:42Z | 241 | 3376 | 50 | 0 | 0 | 0 |
| 10 | 18:37:48Z | 191 | 3376 | 50 | 0 | 0 | 0 |
| 11 | 18:37:56Z | 141 | 3376 | 50 | 0 | 0 | 0 |
| 12 | 18:38:02Z | 91 | 3376 | 50 | 0 | 0 | 0 |
| 13 | 18:38:08Z | 41 | 3375 | 27 | 0 | 0 | 0 |
| **Total** | 18:36:26Z–18:38:14Z | 641 → 14 | 3373 → 3375 | **627** | **0** | **0** | 0 |

- Prova dos 627 tips apagados: 626 `mirror:name+sha-equals-upstream` + 1 `ancestry:tip-is-ancestor-of-dev` (`production`). Lista completa com SHA e prova em `evidence/deleted-branches.txt`.
- Cenário de borda (prova falhar na execução): não acionado — 0 mantidos, 0 divergências.
- Fim dos lotes: 18:38:14Z, fork com **14 heads**, upstream com 3375 heads.

## Estado final

- Fork `origin`: **14 heads** = `dev` + os 13 branches fork-only mantidos.
- `private`: só `dev`; tag `archive/master` = `d4c9f7f18ae869830f479d11b771d8abecd6e990`.
- Refs locais de tracking após `fetch --prune`: `origin/HEAD` → `origin/dev`, `origin/dev`, os 13 `origin/<fork-only>` e `private/dev`.
- `git log --all --oneline --not dev` = **575 commits**: 574 alcançáveis pelos 13 branches fork-only mantidos + 2 das tags pré-existentes `v1.1.44` e `pr-29948-screenshots` (1 commit em comum). Nenhum commit exclusivo de branch apagado: todo tip apagado é espelho do upstream ou ancestral do `dev`, e todos os objetos existiam no repositório local antes da exclusão.
- Tags: 915 tags locais intactas (913 alcançáveis de `dev`; as 2 pré-existentes acima não são); `archive/*` local = `archive/master`. Nenhuma tag `archive/*` foi exigida: 0 dos 13 fork-only estavam mesclados em `dev`.

## Pendências e observações

- **13 branches fork-only mantidos e pendentes** (decisão do dono: não mesclados em `dev` → não apagar, sem tag `archive/*`):

| Branch | Tip (fork) | Upstream (mesmo nome) |
|---|---|---|
| `beta` | `d33f6f2c9a4bd58d852609baac0b4da8c7dc439f` | ausente |
| `collapse-questions` | `611e6160109b209f6b28240437e8b4e631bd5683` | outro SHA (`f70df41702658af6f8410cb8b5a2a8d0fed86342`) |
| `command-timeout` | `82f47f2c682e092af299acfc2eee46b64cfa6a08` | ausente |
| `diff-branch-source` | `5ad6157a0849cd70392d26091740a4cb1a525a55` | ausente |
| `effect-beta-83` | `71d1fdfac9d333fdf8281a7029e853c2a4644ecd` | ausente |
| `feat/tui-render-state-dump` | `7e71e37a9b4c76fbc09f6bb36f380e7f08ea6c84` | outro SHA (`18e345ea34957fff9e7c6fd6506c01bdef4e648d`) |
| `feature/expand-paste-summary` | `5aad254f6899b6c24c9f33209c3904516cfdc771` | outro SHA (`8076160300f463445578802f92445e536310b626`) |
| `fix/tui-palette-question-mode` | `124714ca3a102817d35fb91ef5a951aba69f50ca` | outro SHA (`83bee1e7768b46c5ca2455e52f79e10ac4ecf451`) |
| `oc-node` | `83c58373a0102cd7188cb368344b03270df04441` | ausente |
| `otui-native-yoga` | `7ad22e7e42e2ac253b9a48ecda2661e821d13f57` | outro SHA (`9779a70e016f82bb2965d9b5f235025f2ea653f8`) |
| `refactor/tui-v2-api` | `ddec219a827930d40410ee9ca17d022087f2ab2c` | ausente |
| `snapshot-system` | `d38341d7f077c4d8030afb21898b61f8ff820c0f` | ausente |
| `tui-tips-fix` | `19df0c2eea2ac37c08bd81bf7a90cda1eef86ffd` | ausente |

- `master` local: já não existia desde a consolidação do dono em 2026-11-20 (tag `archive/master` = `d4c9f7f18`, mesclada em `dev` com `-s ours --allow-unrelated-histories` em `fa8e37810`, árvore inalterada). Nada a fazer; o commit está no histórico do `dev`.
- Infraestrutura do harness Paperclip neste runtime Linux (não é entregável do card): o workspace em `.paperclip/worktrees/FBR-117-normatiza-o-opencode-commit-merge-e-limpeza-de-branches` cria o branch local `FBR-117-normatiza-o-opencode-commit-merge-e-limpeza-de-branches` (em `10b6672be`) e o diretório não rastreado `.paperclip/` (105 MB). `.paperclip/` foi adicionado apenas ao `.git/info/exclude` local (sem alterar `.gitignore`) para `git status --porcelain` ficar vazio; o branch do worktree é da plataforma e não foi removido (a sessão roda dentro dele).
- Nenhum código, dependência, CI ou feature alterado; nenhum segredo; apenas arquivos em `.docs/`.
