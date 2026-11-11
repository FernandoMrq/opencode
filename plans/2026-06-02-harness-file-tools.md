# Plano: Harness file/shell tools — bugs, lacunas e novas tools

**Data:** 2026-06-02
**Escopo:** `packages/opencode/src/tool/`, `packages/opencode/src/file/`, `packages/opencode/src/shell/`, `packages/opencode/src/tool/shell/`
**Status:** draft aguardando revisão

## 0. Contexto

O modelo hoje usa `bash` (PowerShell/gitbash) com `Get-ChildItem`, `cat`, `grep`, `Test-Path`, etc. para coisas que já têm (ou deveriam ter) tool dedicada. Isso:

- Desperdiça tokens com saída de shell não-estruturada.
- Produz saída com encoding inconsistente em PT-BR (acentos, UTF-16, etc).
- Força o permission system a avaliar comandos de shell em vez de tools declarativas.
- Em PowerShell 5.1, comandos simples viram 5+ linhas (`Test-Path` + `Get-ChildItem | Where-Object` + ...).

## 1. Status atual (questões já vistas)

Edits já aplicados neste working tree:

### 1.1 `packages/opencode/src/tool/read.txt`
- Reescrito pra liderar com "List a directory" como uso primário.
- Bane `ls`/`Get-ChildItem`/`gci`/`dir`/`tree` explicitamente.
- Documenta `offset`/`limit` pra paginar diretórios grandes.
- Documenta paralelismo e Image/PDF attachments.

### 1.2 `packages/opencode/src/tool/shell/shell.txt`
- Adicionada seção `# When NOT to use this tool` no topo, antes do `${commandSection}`.
- Mapeia cada anti-pattern PowerShell/bash pro tool dedicado.
- Torna a regra visível na listagem de tools, não só na invocação.

### 1.3 `packages/opencode/src/tool/shell/prompt.ts`
- `bashCommandSection`: trocou "use `ls` to verify" por "use the `read` tool". Adicionou `ls` à lista de comandos a evitar. Adicionou linha "List a directory: Use Read" no bloco de tools dedicadas.
- `powershellCommandSection`: trocou `Test-Path` por `read`. Adicionou linha "List a directory: Use Read (NOT Get-ChildItem / dir / tree)".

**Resultado esperado:** o modelo passa a usar `read` pra listar diretórios e evita `Get-ChildItem` mesmo no PowerShell. Não verificado empiricamente — precisa do `bun dev` num projeto Windows real.

## 2. Phase 0 — Preparação

- [ ] Criar branch `fix/harness-file-tools` a partir de `dev`.
- [ ] Adicionar `plans/` ao controle de versão (verificar se já não está no `.gitignore`).
- [ ] Convenções de commit: `fix(tool):` pra bugs, `feat(tool):` pra features, `docs:` pra prompt edits.
- [ ] Adicionar arquivo de plano `2026-06-02-harness-file-tools.md` em `plans/`.
- [ ] Confirmar com maintainer ordem de merge.

## 3. Phase 1 — Bugs (ordem por impacto)

### 3.1 `fix(tool/read):` melhorar fuzzy match no `miss` handler
- **Arquivo:** `packages/opencode/src/tool/read.ts:50-71`
- **Problema:** `item.toLowerCase().includes(base) || base.toLowerCase().includes(item)` sugere arquivos errados. Só olha o diretório-pai.
- **Fix:**
  - Usar `fuzzysort` (já em `packages/opencode/src/file/index.ts:636`) com threshold 0.3.
  - Recursar 1 nível (subdiretórios imediatos) antes de falhar.
  - Limitar a 3 sugestões como hoje.
- **Test:** `packages/opencode/test/tool/read.test.ts` — adicionar caso "file not found in subdir" e "fuzzy match should not suggest wrong prefix".
- **Impacto:** reduz fall-back pra `ls`/`Test-Path` quando o modelo erra capitalização ou path.

### 3.2 `fix(tool/read):` detectar UTF-16 BOM antes do threshold binário
- **Arquivo:** `packages/opencode/src/tool/read.ts:154-199`
- **Problema:** Heurística de "30% bytes não-imprimíveis" marca `.bat`/`.ps1`/`.reg` salvos em UTF-16 (padrão do Notepad Windows) como binário. `read` recusa, modelo vai pro `Get-Content -Encoding Unicode`.
- **Fix:**
  - Antes do `isBinaryFile`, checar BOM: `FF FE` (UTF-16 LE), `FE FF` (UTF-16 BE), `EF BB BF` (UTF-8).
  - Decodificar via `TextDecoder('utf-16le' | 'utf-16be' | 'utf-8')` quando aplicável.
  - Manter threshold 0.3 só para arquivos sem BOM.
- **Test:** arquivo `.bat` com `chcp 65001` em UTF-16 LE.
- **Impacto:** alto no Windows. Resolve o caso real de scripts legados.

### 3.3 `fix(tool/grep):` adicionar `count` e remover instrução pro shell
- **Arquivos:** `packages/opencode/src/tool/grep.ts:14-22`, `packages/opencode/src/tool/grep.txt:7`
- **Problema:** `grep.txt:7` diz literalmente "use the Bash tool with `rg` (ripgrep) directly" pra contar matches. Tool sem `count` força ida ao shell.
- **Fix:**
  - Schema: `count: Schema.optional(Schema.Boolean)` — mapeia pra `rg --count`, retorna `path: count` por arquivo.
  - Schema: `headLimit: Schema.optional(NonNegativeInt)` — limita matches retornados, sem truncar lista final.
  - Reescrever `grep.txt` removendo a instrução de bash+rg.
- **Test:** `packages/opencode/test/tool/grep.test.ts` — caso `count: true` e `headLimit: 10`.
- **Impacto:** médio. Corta um padrão recorrente de "use `rg --count pattern`" no shell.

### 3.4 `fix(tool/glob):` expor `limit`/`offset`/`type`/`sort`
- **Arquivo:** `packages/opencode/src/tool/glob.ts:54-69`
- **Problema:** Hardcoded `limit = 100`, sort por mtime, sem `offset`/`type`/`sort`/`hidden`. Modelo com 5000 `*.ts` perde 99% e vai pro shell.
- **Fix:**
  - Schema: `limit: Schema.optional(NonNegativeInt)` (default 100, max 1000), `offset: Schema.optional(NonNegativeInt)`.
  - Schema: `type: Schema.optional(Schema.Literals(["file", "directory"]))`.
  - Schema: `sort: Schema.optional(Schema.Literals(["mtime", "name"]))` (default `mtime` pra retrocompat).
  - Schema: `hidden: Schema.optional(Schema.Boolean)` (default false — ripgrep já não inclui `.git` mas inclui outros dotfiles).
- **Test:** caso `limit: 5`, `offset: 10`, `type: "directory"`.
- **Impacto:** alto. Repo grande + modelo paginando.

### 3.5 `fix(tool/read):` expor `limit`/`offset`/`type`/`hidden` na listagem de diretório
- **Arquivo:** `packages/opencode/src/tool/read.ts:73-87`
- **Problema:** listagem de diretório não tem `hidden`/`limit`/`type`. Modelo recebe 2000 entries sem filtro.
- **Fix:**
  - Schema: `limit`, `offset`, `type`, `hidden` (reaproveitar ideia do glob).
  - Atualizar `read.txt` com exemplos.
- **Test:** diretório com `.git/`, `node_modules/`, `dist/` — `hidden: false` deve omitir.

### 3.6 `fix(tool/read):` aceitar path relativo
- **Arquivo:** `packages/opencode/src/tool/read.ts:30`
- **Problema:** Schema description diz "the absolute path to the file or directory". Implementação aceita relativo em `path.isAbsolute(filepath) ? filepath : path.resolve(...)` (linha 207-209), só não documenta.
- **Fix:** mudar description para "absolute or relative path (relative paths resolve to the working directory)".
- **Impacto:** baixo (cosmético + economia de tokens).

## 4. Phase 2 — Expor `tree` que já existe

### 4.1 `feat(tool):` criar `tree` tool
- **Origem:** `packages/opencode/src/file/ripgrep.ts:419-472` — `Ripgrep.tree` já implementado, robusto, filtra `.opencode`, tem `limit`.
- **Arquivo novo:** `packages/opencode/src/tool/tree.ts` + `tree.txt`
- **Schema:**
  - `path: Schema.optional(Schema.String)` — diretório raiz.
  - `limit: Schema.optional(NonNegativeInt)` — max entries (default 200, max 2000).
  - `maxDepth: Schema.optional(NonNegativeInt)` — limita profundidade (delegar pro ripgrep `--max-depth`).
  - `hidden: Schema.optional(Schema.Boolean)` — incluir dotfiles.
- **Registrar:** `packages/opencode/src/tool/registry.ts:128` (ao lado de `globtool`).
- **Permissão:** novo `permission: "tree"`. Adicionar default em `packages/opencode/src/permission/`.
- **Test:** diretório com 3 níveis, `limit: 50`, `maxDepth: 2`.
- **Impacto:** alto em Windows (não tem `tree.com` por padrão, modelo sempre ia pro shell).

## 5. Phase 3 — Novas tools

Ordem por impacto estimado (token economy + reduzir shell).

### 5.1 `feat(tool):` `stat` (metadados de arquivo/dir)
- **Substitui:** `Get-Item`, `ls -la`, `stat`, `(Get-Item).Length`.
- **Schema:**
  - `filePath: Schema.String` — arquivo ou diretório.
- **Retorno:** tipo (`file`/`directory`/`symlink`), size, mtime, ctime, mode (Unix), hidden (Windows).
- **Implementação:** `AppFileSystem.stat` (já existe em `core/filesystem`).
- **Test:** arquivo regular, diretório, symlink.

### 5.2 `feat(tool):` `head` e `tail`
- **Substitui:** `Get-Content -Head 50`, `Get-Content -Tail 50`, `head -n 50`, `tail -n 50`.
- **Schema:** `filePath`, `lines: PositiveInt` (default 50), `mode: Schema.Literals(["head", "tail"])` (default `head`).
- **Implementação:** `read` com `offset` calculado; `read` + array reverse pra tail.
- **Test:** arquivo de 1000 linhas, `tail: 10` retorna 990-1000.

### 5.3 `feat(tool):` `count` (linhas/palavras/bytes)
- **Substitui:** `wc -l`, `(Get-Content).Count`, `Measure-Object -Line`.
- **Schema:** `filePath`, `mode: Schema.Literals(["lines", "words", "bytes", "all"])` (default `lines`).
- **Implementação:** stream do arquivo, contadores incrementais.
- **Test:** arquivo multilinha UTF-8 e UTF-16.

### 5.4 `feat(tool):` `diff` entre dois arquivos
- **Substitui:** `diff`, `Compare-Object`, `fc`.
- **Schema:** `a: Schema.String`, `b: Schema.String`, `format: Schema.Literals(["unified", "context", "side-by-side"])` (default `unified`).
- **Implementação:** `diff.createTwoFilesPatch` (já usada em `edit.ts:10`).
- **Test:** dois arquivos `.ts`, output unified.

### 5.5 `feat(tool):` `mkdir` (seguro)
- **Substitui:** `mkdir`, `New-Item -ItemType Directory`.
- **Schema:** `filePath: Schema.String`, `parents: Schema.optional(Schema.Boolean)` (default true).
- **Implementação:** `AppFileSystem.makeDirectory`/`makeDirectoryP`.

### 5.6 `feat(tool):` `delete` (seguro, com confirmação)
- **Substitui:** `rm`, `Remove-Item`, `del`.
- **Schema:** `filePath: Schema.String`, `recursive: Schema.optional(Schema.Boolean)` (default false).
- **Risco:** shell `rm -rf` é vetor comum. Tool com `recursive: true` deve pedir confirmação extra.
- **Permissão:** `delete` separada de `edit`.

### 5.7 `feat(tool):` `move` e `copy`
- **Substitui:** `mv`, `Move-Item`, `cp`, `Copy-Item`.
- **Schemas simples:** `from`, `to`. `overwrite: Boolean` (default false) — obrigatório p/ `move`.

### 5.8 `feat(tool):` `du` (tamanho de diretório)
- **Substitui:** `du -sh`, `(Get-ChildItem -Recurse | Measure-Object -Sum Length).Sum`.
- **Schema:** `path: Schema.String`, `human: Schema.Boolean` (default true).
- **Implementação:** walk recursivo com `AppFileSystem.readDirectoryEntries` + `stat`.
- **Status:** candidato a backlog. Usar pouco. Cortar se escopo apertar.

## 6. Phase 4 — Tests + docs

- [ ] Unit tests por tool (read, glob, grep, tree, stat, head, tail, count, diff, mkdir, delete, move, copy, du).
- [ ] Integration test: modelo recebe prompt e escolhe `read` em vez de `Get-ChildItem` (smoke test em `packages/opencode/test/acp/tool.test.ts`).
- [ ] Atualizar `packages/opencode/src/tool/*.txt` removendo menções a "use bash for X" e substituindo por "use <new-tool>".
- [ ] Atualizar `AGENTS.md` na seção "Module shape" se novos tools mudarem barrel exports.
- [ ] Atualizar `packages/opencode/test/tool/parameters.test.ts` se algum schema mudou.

## 7. Phase 5 — Validação

- [ ] Rodar `bun typecheck` em `packages/opencode` após cada phase.
- [ ] Rodar `bun lint` em `packages/opencode`.
- [ ] Rodar `bun test` em `packages/opencode` — verificar zero regressão.
- [ ] Smoke test manual:
  - Windows 11 + PowerShell 5.1: prompt que liste 5 arquivos. Esperar `read` e `glob`, não `Get-ChildItem`.
  - Windows 11 + gitbash: prompt que procure padrão. Esperar `grep`, não `rg pattern`.
  - Windows 11 + gitbash: prompt que mostre diretório recursivo. Esperar `tree`, não `tree`/`find`.
  - Arquivo `.bat` UTF-16: `read` deve devolver texto decodificado.
- [ ] Contar tokens antes/depois com 3 prompts reais (script em `script/bench-token-economy.ts` se necessário).

## 8. Riscos e fora de escopo

- **Não fazer:** mudanças em `apply_patch` (já coberto em outro plano, ver `.cursor/plans/wa-commands_recovery_b7456183.plan.md`).
- **Não fazer:** mudar `Shell` selection logic em `shell/shell.ts` (já funciona).
- **Risco:** tools novos (`delete`, `move`) precisam de revisão extra de permissão pra não abrir vetor.
- **Risco:** `count`/`head`/`tail` no schema do `read` podem duplicar funcionalidade. Decidir:
  - **Opção A:** adicionar como parameters opcionais no `read` (`head?: number`, `tail?: number`, `count?: boolean`).
  - **Opção B:** tools separados (`stat`, `head`, `tail`, `count`).
  - **Recomendação:** B — facilita permission granular, mas é mais superfície de tool. Validar com maintainer.

## 9. Critérios de aceite por phase

| Phase | Critério |
|---|---|
| 0 | Plano aprovado, branch criada, conventional commits alinhados |
| 1 | Todos os 6 bugs com testes; smoke test em Windows passa |
| 2 | `tree` registrado em `registry.ts`, sem regressão nos tools existentes |
| 3 | Tools novos com tests; permission system cobre cada um; prompt edits feitos |
| 4 | Cobertura de teste > 80% nos novos tools; docs atualizadas |
| 5 | `bun typecheck`, `bun lint`, `bun test` verdes; smoke tests manuais OK |

## 10. Questões abertas pro maintainer

1. **Phase 5.5-5.7 (`mkdir`/`delete`/`move`/`copy`)** — manter como tools separados ou unificar em um `fs` tool com `operation: "mkdir" | "delete" | ...`? Tradeoff: granularidade de permission vs. superfície.
2. **`head`/`tail` como flags do `read` ou tools separados?** Idem.
3. **`du`** vale a pena ou é nicho? Modelo usa muito ou pouco?
4. **Permissões default:** novos tools (`tree`, `stat`, `count`, `head`, `tail`, `diff`) devem vir com `action: "allow"` ou `action: "ask"`? Sugestão: `allow` (read-only), `ask` pros destrutivos.
5. **Phase 4 de prompt edits** — vale revisar `edit.txt` e `write.txt` também? Suspeito que tenham referências cruzadas antigas.
6. **Manter compatibilidade do schema do `read`** — adicionar `limit`/`offset`/`type`/`hidden` é backwards-compatible (todos opcionais). Confirmar OK.
7. **`shell.txt` mudou de tamanho** — impacto no contexto? Antes ~21 linhas, agora 32. Verificar com modelo se a versão nova ajuda ou atrapalha.

## 11. Apêndice — arquivos tocados

| Arquivo | Motivo |
|---|---|
| `packages/opencode/src/tool/read.txt` | Phase 1.1 — descrição reformulada |
| `packages/opencode/src/tool/read.ts` | Phase 1.1, 1.2, 1.5, 1.6 — miss/UTF-16/params/descrição |
| `packages/opencode/src/tool/shell/shell.txt` | Phase 1.1 — seção "When NOT to use" |
| `packages/opencode/src/tool/shell/prompt.ts` | Phase 1.1 — anti-pattern rules |
| `packages/opencode/src/tool/grep.ts` | Phase 1.3 — count/headLimit |
| `packages/opencode/src/tool/grep.txt` | Phase 1.3 — remover instrução pro shell |
| `packages/opencode/src/tool/glob.ts` | Phase 1.4 — limit/offset/type/sort/hidden |
| `packages/opencode/src/tool/glob.txt` | Phase 1.4 — descrever params novos |
| `packages/opencode/src/tool/tree.ts` (novo) | Phase 2.1 — wrapper de `Ripgrep.tree` |
| `packages/opencode/src/tool/tree.txt` (novo) | Phase 2.1 — descrição |
| `packages/opencode/src/tool/registry.ts` | Phase 2.1, 3.* — registrar tools novos |
| `packages/opencode/src/permission/*` | Phase 2.1, 3.5-3.7 — defaults |
| `packages/opencode/src/tool/stat.ts` (novo) | Phase 3.1 |
| `packages/opencode/src/tool/head.ts` (novo) | Phase 3.2 |
| `packages/opencode/src/tool/tail.ts` (novo) | Phase 3.2 |
| `packages/opencode/src/tool/count.ts` (novo) | Phase 3.3 |
| `packages/opencode/src/tool/diff.ts` (novo) | Phase 3.4 |
| `packages/opencode/src/tool/mkdir.ts` (novo) | Phase 3.5 |
| `packages/opencode/src/tool/delete.ts` (novo) | Phase 3.6 |
| `packages/opencode/src/tool/move.ts` (novo) | Phase 3.7 |
| `packages/opencode/src/tool/copy.ts` (novo) | Phase 3.7 |
| `packages/opencode/src/tool/du.ts` (novo) | Phase 3.8 |
| `packages/opencode/test/tool/*` | Phase 1-4 — testes por tool |
| `AGENTS.md` | Phase 4 — barrel exports |
| `.gitignore` | Phase 0 — liberar `plans/` |
