# FBR-31 — Evaluate and commit pending work in opencode — QA

Data: 2026-11-10. Repo: este repositório (fork de opencode), branch `dev`.
Base do card: `10b6672be` (= `origin/dev`). HEAD entregue: `d5b1cad2c`.
Commits entregues: `be7fca022` (`.docs/STATUS.md`) e `d5b1cad2c` (2 planos).
QA: 4 · deepseek-v4.1-flash. Nenhum código de produto, commit ou push feito pelo QA.

Comando de verificação do repositório: `.docs/STATUS.md` tem `verify: ""` vazio,
`AGENTS.md` não tem seção "How to verify" e o script `test` da raiz recusa rodar
(`do not run tests from root`). Por isso a verificação executada é a do próprio
card (bloco **Verification**), que é a fonte de verdade aplicável a um chore
docs-only. Nenhum teste de produto se aplica: o card põe testes/builds fora de escopo.

Transcript completo: `evidence/verify.log` (comandos repo-relativos e saídas).

## Cenários

| # | Cenário | Tipo | Resultado | Comando | Evidência |
|---|---|---|---|---|---|
| 1 | Gherkin 1 — cada commit toca só arquivos que pertencem juntos | e2e (estado git) | PASS | `git show --stat HEAD` / `git show --stat HEAD~1` / `git diff --name-status 10b6672be..HEAD` | `verify.log` §S1: `be7fca022` só `.docs/STATUS.md` (19 linhas); `d5b1cad2c` só os 2 arquivos de `plans/` (430 linhas); base→HEAD = 3 arquivos, todos `A` |
| 2 | Gherkin 1 — nenhum arquivo que vale guardar ficou fora do histórico | e2e (estado git) | PASS | `git status --porcelain --untracked-files=all` | `verify.log` §S1: saída vazia antes do QA criar esta pasta |
| 3 | Gherkin 1 — nada foi pushado, stashado ou resetado | e2e (estado git) | PASS | `git rev-parse origin/dev`, `git log --oneline origin/dev..HEAD`, `git branch -vv`, `git stash list`, `git reflog show dev` | `verify.log` §S1: `origin/dev` ainda em `10b6672be`; `dev` `ahead 2`; stash vazio; reflog só `commit`, `commit`, `branch: Created from origin/dev` |
| 4 | Gherkin 2 — artefatos/arquivos que não valem ficaram intocados ou no `.gitignore`, nunca commitados, e a decisão está registrada | e2e (estado git) | PASS (vazio) | `git diff --name-only 10b6672be..HEAD -- .gitignore`, `git diff --name-status 10b6672be..HEAD` | `verify.log` §S2: `.gitignore` não foi tocado e o range só adiciona 3 docs; não havia artefato/segredo. Decisão registrada no comentário do dev no card (`a0758972`): nenhum arquivo descartado, ignorado ou apagado |
| 5 | Edge: input vazio — árvore limpa antes do QA | e2e (estado git) | PASS | `git status --porcelain --untracked-files=all` | `verify.log` §S1 (capturado antes de criar `.docs/qa/FBR-31/`) |
| 6 | Edge: nenhum trabalho do owner foi apagado | e2e (estado git) | PASS | `git diff --name-status --diff-filter=D 10b6672be..HEAD` | `verify.log` §S1: saída vazia (zero deleções no range) |
| 7 | Edge: conteúdo íntegro, igual ao que o dev declarou | e2e (estado git) | PASS | contagem de linhas dos 3 arquivos + `git diff --stat` | `verify.log` §S3: 19 / 247 / 183 linhas, batendo com `19 + 247 + 183 = 449` inserções do range |
| 8 | Edge (segurança): nenhum segredo/credencial commitado | e2e (grep) | PASS | grep de padrões (`sk-`, `AKIA…`, `ghp_…`, `xox?-`, chave privada, `api_key/secret/password/Bearer …` em atribuição) + `git ls-files .env` + filtro de nomes de arquivo | `verify.log` §S2: zero ocorrências; `.env` não existe e não está rastreado; nenhum arquivo de credencial no range |
| 9 | Edge: nenhuma regra de ignore nova esconde pendência | e2e (estado git) | PASS | `git diff --name-only 10b6672be..HEAD -- .gitignore` | `verify.log` §S2: saída vazia |
| 10 | Edge (erro): existe comando de verify do repositório para rodar? | — | N/A documentado | `Select-String .docs/STATUS.md "^verify:"`, `Select-String AGENTS.md "verif"`, script `test` da raiz | `verify.log` §S4: `verify: ""`, nenhuma seção no `AGENTS.md`, `test` da raiz recusa de propósito. A verificação aplicável é a do card |
| 11 | Edge (concorrência): dois escritores no mesmo branch/remote | — | N/A | — | Card é local-only, sem push e sem merges; `origin/dev` intocado. Não há corrida a testar |

Total: **9 PASS, 0 FAIL, 2 N/A justificados**.

## Observações (não bloqueiam o aceite)

1. O parecer do review (`403d241d`) afirma "branch `dev` local, sem remote
   configurado". Isso está incorreto: existe `origin`
   (`git@github.com:FernandoMrq/opencode.git`) e `dev` rastreia `origin/dev`
   (`ahead 2`). A conclusão importante — nada foi pushado — se confirma:
   `origin/dev` continua em `10b6672be`. Só a justificativa estava errada.
2. `.docs/STATUS.md` é um stub: `verify: ""` e `owner_repo: ""` vazios e a tabela
   "Open cards" sem linhas. Herança legítima da varredura FBR-12; não é critério
   deste card (que só pede avaliação e commit). Preencher esses campos merece
   card próprio.
3. QA não adicionou teste ao branch. Os cenários são invariantes de estado git de
   um chore docs-only cujo escopo proíbe rodar testes/builds; um script de teste
   commitado excederia o escopo e sujaria a entrega. A prova é o transcript acima.

## Artefatos do QA

- `report.md` (este arquivo)
- `evidence/verify.log` (transcript dos comandos e saídas)

Esta pasta `.docs/qa/FBR-31/` é evidência de QA, deixada **não commitada**
(untracked), como nos outros repos da Fábrica. Nenhum arquivo rastreado, commit
ou ref foi alterado pelo QA; a única entrada nova em `git status` é esta pasta.
Nenhum segredo, mídia bruta, token ou caminho absoluto fora do repositório foi
gravado.
