# QA · FBR-117 · Limpeza de branches do `opencode`

- Card: FBR-117 · branch `dev` (operação in-place, sem worktree `factory/*`)
- Data: 2026-11-18
- Revisão aprovada anteriormente: `origin/dev...dev`, 4 commits, 5 arquivos, +627 linhas, só documentação
- Repositório verify: vazio (`.docs/STATUS.md` `verify: ""`, repo `state: pausado`); a verificação é o estado git do próprio card.
- Veredito: **vermelho** — 0 de 4 cenários da tabela passaram. A parte local passa; a parte remota (push do `dev` e exclusões) não foi executada.

## Cenários

| # | Cenário | Tipo | Comando que prova | Resultado | Evidência |
|---|---|---|---|---|---|
| T1 | Árvore limpa e só o `dev` | e2e (git) | `git status --porcelain`; `git branch`; `git ls-remote --heads <origin-https>` | **FAIL** — árvore limpa (ok); local: `dev` + `master` (`master` mantido por decisão do dono, desvio autorizado); remoto: **641 heads**, esperado 1 | saída abaixo |
| T2 | Nenhum commit perdido | integração (git) | `git tag -l 'archive/*'`; `git log --all --oneline --not dev` | **FAIL** — nenhuma tag `archive/*` criada; `git log --all --not dev` lista 3930 commits, nenhum apagado até agora (sem perda); critério ainda não atingível antes da exclusão remota | saída abaixo |
| T3 | Prova de espelho refeita na execução | integração (git) | `git ls-remote` do fork e do upstream, por lote, com data e contagem | **FAIL (pendente)** — nenhuma execução de lote; prova do dev é de 2026-11-17 | — |
| T4 | Commit sem segredo | unit (grep + git) | `git check-ignore -v --no-index` por arquivo; varredura de padrões de segredo; `git diff origin/dev...dev` | **FAIL no escopo** — segredos: pass (zero ocorrências reais); check-ignore: pass (exit 1 nos 5 arquivos); escopo: o range tem 4 commits (STATUS, `plans/` ×2, evidência FBR-31), e o card pede commit só com `.docs/qa/FBR-31/` | saída abaixo |

### Cenários do Gherkin

- **Feliz (push + exclusão em lote + tags `archive/*`)**: FAIL. Nenhum push e nenhuma exclusão foram feitos. O remoto segue com 641 heads e 0 tags `archive/*`.
- **Erro (fork-only ou `master` sem decisão do dono)**: não exercitado. Nada foi apagado, e `master` está presente.
- **Borda (prova de espelho falha na execução)**: não exercitado, pois não houve execução de lote. Pendente da execução.

## Saídas (resumidas, sem credenciais nem caminhos pessoais)

```
git status --porcelain                       -> (vazio)
git branch --format='%(refname:short)'       -> dev, master
git rev-list --count origin/dev..dev         -> 4
git ls-remote --heads <origin-https> | wc -l -> 641   (dev presente: 1)
git ls-remote --tags <origin-https> | grep -c archive/ -> 0
git tag -l 'archive/*'                       -> (vazio)
git log --all --oneline --not dev | wc -l    -> 3930
git merge-base dev master                    -> (sem merge-base, exit 1)
git check-ignore -v --no-index <5 arquivos>  -> exit 1 em todos (não ignorados)
varredura de segredos no diff origin/dev...dev -> 0 ocorrências reais (2 hits são o texto da própria verificação no relatório do FBR-31)
varredura de caminho absoluto/dado pessoal    -> 0
```

## Achados

1. **Remoto não executado (bloqueia T1, T2, T3)**: o aceite principal do card (641 → 1 head, tags `archive/*`, push do `dev`) não aconteceu. O dev declarou que o papel dele proíbe escrita remota (STANDARDS §5). Essa execução precisa de quem tenha credencial de escrita e autorização: Gateway, ou um dev com autorização explícita do dono.
2. **Escopo do commit (T4)**: a evidência do FBR-31 está dentro do escopo, mas o range também traz `plans/2026-06-02-harness-file-tools.md` e `plans/2026-06-15-background-shell-review.md`, que estão fora do escopo listado no card (só git, `.docs/qa/FBR-31/` e `.docs/STATUS.md`). Decidir se ficam ou saem do PR.
3. **`.docs/STATUS.md` desatualizado (DoD não cumprido)**: o frontmatter ainda diz `next_step: "Answer the FBR-117 owner question..."` e `blocker: "Remote cleanup waits for the owner's answer..."`. A resposta do dono foi registrada em 2026-11-17. O revisor já tinha apontado isso como achado menor; continua aberto.
4. **Rótulo `master` (T1)**: o cenário diz "só `dev`" localmente, mas a decisão do dono é "master fica". Registrado como desvio autorizado, não como falha do dev.

## Pendências para o Gateway

- Executar a parte remota no escopo autorizado (push do `dev` em `c66eadb7d`; tags `archive/*` para os fork-only mesclados; exclusão dos 626 espelhos e de `production` em lotes, com prova refeita por lote).
- Atualizar `.docs/STATUS.md` com o `next_step` real.
- Decidir sobre os dois arquivos de `plans/` no PR.

## Próxima ação

Voltar para `in_progress` com o resumo acima. Nenhum código de produto foi alterado; nenhuma exclusão ou push foi feito nesta execução.
