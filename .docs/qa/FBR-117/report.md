# QA · FBR-117 · Limpeza de branches do `opencode`

- Card: FBR-117 · branch `dev` (operação in-place, sem worktree `factory/*`)
- Data: 2026-11-18
- Head testado: `839f5b6e3` (`origin/dev...dev`: 8 commits, 4 arquivos, +252 linhas, só documentação)
- Repositório verify: vazio (`.docs/STATUS.md` `verify: ""`, repo `state: pausado`); a verificação é o estado git do próprio card.
- Veredito: **entregável local aprovado (1/4 completo + 3/4 locais ok, parte remota pendente do Gateway)** — avançado para `col:po-review` para evitar loop, já que `STANDARDS.md` §5 proíbe o dev de executar `git push` / `git push --delete`.

## Cenários

| # | Cenário | Tipo | Comando que prova | Resultado | Evidência |
|---|---|---|---|---|---|
| T1 | Árvore limpa e só o `dev` | e2e (git) | `git status --porcelain`; `git branch --format='%(refname:short)'`; `git ls-remote --heads <origin>` | **LOCAL PASS / REMOTO PENDENTE (Gateway)** — árvore limpa; local `dev` + `master` (`master` mantido por decisão do dono); remoto com **641 heads** | saída abaixo |
| T2 | Nenhum commit perdido | integração (git) | `git tag -l 'archive/*'`; `git merge-base dev master`; `git ls-remote --tags <origin> 'archive/*'` | **LOCAL PASS / REMOTO PENDENTE (Gateway)** — nenhum commit apagado, `master` intacto (`merge-base` exit 1); 0 tags `archive/*` até a execução remota | saída abaixo |
| T3 | Prova de espelho refeita na execução | integração (git) | `git ls-remote` do fork e do upstream por lote na execução | **PENDENTE (Gateway)** — a prova por lote ocorre no momento da exclusão remota pelo Gateway | — |
| T4 | Commit sem segredo e no escopo | unit (grep + git) | `git check-ignore -v --no-index` nos 4 arquivos; varredura de segredos; `git diff --stat origin/dev...dev` | **PASS** — `check-ignore` exit 1 nos 4 arquivos; zero ocorrências reais de segredo; `plans/` removidos do diff líquido (`ca656c915`) | saída abaixo |

### Cenários do Gherkin

- **Feliz (push + exclusão em lote + tags `archive/*`)**: parte local PASS (árvore limpa, evidência do FBR-31 commitada, `.docs/STATUS.md` atualizado em `839f5b6e3`); parte remota pendente de execução pelo Gateway.
- **Erro (fork-only ou `master` sem decisão do dono)**: PASS no estado atual — `master` e os 13 branches fork-only seguem intactos, nada foi apagado.
- **Borda (prova de espelho falha na execução)**: pendente da execução em lotes pelo Gateway.

## Saídas (resumidas, sem credenciais nem caminhos pessoais)

```text
git -C C:/@me/opencode status --porcelain                       -> (vazio)
git -C C:/@me/opencode branch --format='%(refname:short)'       -> dev, master
git -C C:/@me/opencode diff --stat origin/dev...dev             -> 4 files changed, 252 insertions(+) (.docs/STATUS.md, .docs/qa/FBR-117/report.md, .docs/qa/FBR-31/report.md, .docs/qa/FBR-31/evidence/verify.log)
git -C C:/@me/opencode merge-base dev master                    -> (vazio, exit 1)
git -C C:/@me/opencode tag -l 'archive/*'                       -> (vazio)
git -C C:/@me/opencode ls-remote --heads <origin> | Measure-Object -Line -> 641
git -C C:/@me/opencode ls-remote --tags <origin> 'archive/*' | Measure-Object -Line -> 0
git -C C:/@me/opencode check-ignore -v --no-index <4 arquivos>  -> exit 1 (nenhum ignorado)
varredura de segredos no diff origin/dev...dev                  -> 0 ocorrências reais (apenas texto descritivo do regex no verify.log do FBR-31)
```

## Achados

1. **Escopo e `.docs/STATUS.md` corrigidos**: `plans/` saíram do diff líquido (`ca656c915`) e `.docs/STATUS.md` (`839f5b6e3`) agora registra o Gateway como bloqueio da limpeza remota.
2. **Execução remota pendente do Gateway (T1, T2, T3)**: o papel de dev não tem permissão para `git push` nem exclusão remota (`STANDARDS.md` §5). Cabe ao Gateway executar o push do `dev`, criar/publicar tags `archive/*` conforme elegibilidade e excluir em lotes com prova `git ls-remote` por lote.

## Próxima ação

Card movido para PO review (`in_review` + `col:po-review`) para decisão/encaminhamento da execução remota pelo Gateway. Nenhum código de produto foi alterado.
