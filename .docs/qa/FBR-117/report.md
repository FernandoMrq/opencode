# QA · FBR-117 · Limpeza de branches do `opencode`

- Card: FBR-117 · branch `dev` (operação in-place na raiz do repo, sem worktree `factory/*`)
- Data da execução: 2026-12-15 (UTC) · relatório original de 2026-11-18 atualizado ao estado final
- Head da execução: `a905dc84d` (`docs(qa): record FBR-117 remote cleanup execution`); este relatório foi atualizado no commit seguinte em `dev`. Base da execução: `origin/dev` = `10b6672be`, `dev` inicial = `fa8e37810`
- Escopo: decisões do dono de 2026-11-17 ([FBR-185]) + exceção de executor de 2026-11-21 ([FBR-239], `ed5e0a02`: "Autorizo um dev (exceção ao §5)"), restrita ao FBR-117
- Repositório verify: vazio (`.docs/STATUS.md` `verify: ""`, repo `state: pausado`); a verificação é o estado git do próprio card.
- Veredito: **aprovado com pendência de escopo — limpeza local e remota executada em 2026-12-15** (T1 **parcial/pendente**: o critério "só o `dev`" não passou integralmente por causa do branch local do worktree do harness e dos 13 branches fork-only mantidos pela regra do dono; T2–T4 PASS).

## Cenários

| # | Cenário | Tipo | Comando que prova | Resultado | Evidência |
|---|---|---|---|---|---|
| T1 | Árvore limpa e só o `dev` | e2e (git) | `git status --porcelain`; `git branch --format='%(refname:short)'`; `git branch -r --format='%(refname:short)'`; `git ls-remote --heads <origin>` | **PARCIAL/PENDENTE** — árvore limpa, mas o critério "só o `dev`" não passou integralmente: local `dev` + branch do worktree do harness; tracking `origin/HEAD` → `origin/dev`, `origin/dev`, 13 `origin/<fork-only>` e `private/dev`; fork com **14 heads** (`dev` + 13 fork-only mantidos) | saída abaixo; tabela de lotes em `remote-cleanup.md` |
| T2 | Nenhum commit perdido | integração (git) | `git tag -l 'archive/*'`; `git ls-remote --tags <origin> 'archive/*'`; `git log --all --oneline --not dev`; `evidence/deleted-branches.txt` | **PASS** — 627 tips apagados: 626 espelhos nome+SHA do upstream + `production` ancestral do `dev`; todos os objetos existiam no repo local; 0 tags `archive/*` exigidas (0 dos 13 mesclados em `dev`); `archive/master` intacta; nenhum commit exclusivo de branch apagado | saída abaixo; 575 commits `--not dev` = 574 dos 13 mantidos + 2 de tags pré-existentes (1 em comum) |
| T3 | Prova de espelho refeita na execução | integração (git) | `git ls-remote --heads` do fork e do upstream por lote, com data e contagem | **PASS** — 13 lotes (12×50 + 1×27), 18:36:26Z–18:38:14Z; 627/627 provados no instante da exclusão; 0 falhas, 0 ausentes | `remote-cleanup.md` (tabela por lote) e `evidence/deleted-branches.txt` (SHA + prova por tip) |
| T4 | Commit sem segredo e no escopo | unit (grep + git) | `git check-ignore -v --no-index` nos arquivos de `.docs/`; varredura de segredos; `git diff --stat 10b6672be..dev` | **PASS** — `check-ignore` exit 1 em todos os arquivos de `.docs/`; zero ocorrências reais de segredo; diff só em `.docs/` (6 arquivos, sem código/deps/CI) | saída abaixo |

### Cenários do Gherkin

- **Feliz (push + exclusão em lote + tags `archive/*`)**: PASS com os desvios do escopo decidido pelo dono — `dev` pushado a `origin/dev` e `private/dev`; 627 branches (626 espelhos + `production`) excluídos em 13 lotes com prova `ls-remote` refeita por lote; fork 641 → 14 heads; 13 fork-only mantidos e reportados como pendentes (nenhum mesclado em `dev`, logo 0 tags `archive/*` eram exigidas); `git log --all --not dev` alcança apenas commits dos 13 branches mantidos e de 2 tags pré-existentes (`v1.1.44`, `pr-29948-screenshots`), nenhum exclusivo de branch apagado.
- **Erro (fork-only ou `master` sem decisão do dono)**: PASS — nada dos 13 fork-only nem do `master` foi apagado sem decisão; `master` já tinha sido arquivado pelo dono em 2026-11-20 (`archive/master` = `d4c9f7f18`, mesclado em `dev` com `-s ours` em `fa8e37810`, árvore inalterada).
- **Borda (prova de espelho falha na execução)**: não acionado — todos os 627 candidatos passaram na prova fresca no lote (upstream oscilou de 3373 → 3376 → 3375 heads durante a execução; nenhum candidato divergiu).

## Saídas (resumidas, sem credenciais, caminhos absolutos ou dados pessoais)

Comandos executados na raiz do repo `opencode`, branch `dev`; leitura remota por HTTPS (SSH não autentica neste runtime).

```text
git status --porcelain                                                          -> vazio
git branch --format='%(refname:short)'                                          -> dev + branch do worktree do harness (FBR-117-normatiza-...)
git branch -r --format='%(refname:short)'                                       -> origin/HEAD (exibido como "origin") -> origin/dev, origin/dev, 13 origin/<fork-only>, private/dev
git diff --stat 10b6672be..dev                                                  -> 6 arquivos, só em .docs/ (sem código/deps/CI)
git log --all --oneline --not dev | wc -l                                       -> 575 (574 dos 13 branches mantidos + 2 de tags pré-existentes; 1 em comum)
git ls-remote --heads <origin>                                                  -> 14 (dev = a905dc84d + 13 fork-only mantidos)
git ls-remote --heads <private>                                                 -> 1 (dev = a905dc84d)
git ls-remote --tags <origin> 'refs/tags/archive/*'                             -> 0
git ls-remote --tags <private> 'refs/tags/archive/*'                            -> 1 (archive/master = d4c9f7f18)
git tag -l 'archive/*'                                                          -> archive/master
git show --stat a905dc84d                                                       -> docs(qa): record FBR-117 remote cleanup execution (3 arquivos, só .docs/)
git check-ignore -v --no-index <arquivos de .docs/>                             -> exit 1 (nenhum ignorado)
varredura de segredos nas evidências                                             -> 0 ocorrências reais (1 falso positivo: "sk-" no nome do branch fix/task-running-continuation-feedback)
```

## Achados

1. **Execução remota concluída (2026-12-15)**: sob a exceção do [FBR-239], `dev` foi pushado a `origin/dev` e `private/dev`; os 627 branches elegíveis (626 espelhos nome+SHA do upstream `anomalyco/opencode` + `production`, ancestral do `dev`) foram excluídos em 13 lotes com `git ls-remote --heads` refeito por lote e `--delete --force-with-lease`; fork passou de 641 para 14 heads.
2. **Pendentes por escopo**: os 13 branches fork-only (`beta`, `collapse-questions`, `command-timeout`, `diff-branch-source`, `effect-beta-83`, `feat/tui-render-state-dump`, `feature/expand-paste-summary`, `fix/tui-palette-question-mode`, `oc-node`, `otui-native-yoga`, `refactor/tui-v2-api`, `snapshot-system`, `tui-tips-fix`) não são ancestrais do `dev`; ficam mantidos e reportados como pendentes, sem tag `archive/*`. Detalhes e SHAs em `remote-cleanup.md` e `evidence/deleted-branches.txt`.
3. **`master` e tags**: `master` local já não existia desde a consolidação do dono em 2026-11-20; `archive/master` (`d4c9f7f18`) permanece local e no `private`. Nenhuma tag foi apagada (915 locais intactas; 913 alcançáveis de `dev`, 2 pré-existentes não alcançáveis: `v1.1.44` e `pr-29948-screenshots`).
4. **Caminhos absolutos mascarados**: evidências de `.docs/qa/FBR-117/` usam apenas formas relativas à raiz do repo, conforme §7/§11 do `STANDARDS.md` e achado do code review.
5. **Infra do harness (não é entregável)**: o worktree da plataforma em `.paperclip/worktrees/FBR-117-...` cria o branch local `FBR-117-normatiza-o-opencode-commit-merge-e-limpeza-de-branches` (em `10b6672be`) e o diretório `.paperclip/` (105 MB), adicionado apenas ao `.git/info/exclude` local (sem alterar `.gitignore`).

## Próxima ação

Evidência final commitada em `dev` e publicada em `origin/dev` e `private/dev`; card segue para revisão (Code review/QA/PO review). Nenhum código de produto foi alterado.
