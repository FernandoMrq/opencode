# Background shell status — 2026-06-16

## Scope closed in this slice

- Added managed shell `background: "auto"` support in both:
  - `packages/core/src/tool/bash.ts`
  - `packages/opencode/src/tool/shell.ts`
- Kept explicit override behavior:
  - `background: true` forces managed background
  - `background: false` forces foreground
  - `background: "auto"` applies heuristics
- Added config support:
  - `shell_background.auto: true`
  - implemented in:
    - `packages/core/src/config.ts`
    - `packages/core/src/v1/config/config.ts`
    - `packages/core/src/v1/config/migrate.ts`
- Added shared helper:
  - `packages/core/src/shell-background.ts`
- Updated legacy prompt/schema so the model can discover and use the new mode:
  - `packages/opencode/src/tool/shell/prompt.ts`

## Current auto heuristics

The helper currently auto-backgrounds obvious long-lived commands such as:

- `docker compose up` / `docker-compose up` without detach
- `tail -f`, `journalctl -f`, `docker logs -f`, `kubectl logs -f`
- `npm|pnpm|yarn|bun run dev|start|serve|preview|watch`
- `vite`, `nodemon`, `pm2`
- `next|nuxt|astro|webpack|rollup|parcel` with `dev|serve|preview|watch`
- `node|bun|tsc|swc|esbuild --watch`

Pure tests for this live in:

- `packages/core/test/shell-background.test.ts`

## Validation status for the auto slice

Green targets expected for this slice:

- `packages/core`: `bun typecheck`
- `packages/core`: `bun test test/shell-background.test.ts test/tool-bash.test.ts test/process/process.test.ts --timeout 30000`
- `packages/opencode`: `bun typecheck`
- `packages/opencode`: `bun test test/tool/registry.test.ts --timeout 30000`

The registry test confirms that legacy `bash` now exposes `background` with `"auto"` in schema.

## Kill status

The runtime now has focused coverage for both:

- parent-death cleanup:
  - `packages/core/test/shell-background.test.ts`
- explicit managed cancel kill:
  - `packages/core/test/shell-job.test.ts`

The `ShellJob.cancel` proof uses pid-level verification and `tasklist` on Windows, which is more reliable than `process.kill(pid, 0)` in this environment.

## Remaining follow-up

What is still worth tightening later is the process-host death story beyond normal in-runtime cleanup:

- normal shutdown is improved by `AppRuntime.dispose()` before forced exit
- managed background jobs also self-watch the parent pid and kill their child tree if the parent disappears
- truly abrupt death modes still depend on the supervisor surviving long enough to observe that disappearance; that is materially better than before, but it is still not equivalent to OS-native job objects / durable external supervision

Files most relevant for that next slice:

- `packages/core/src/shell-background.ts`
- `packages/core/src/process.ts`
- `packages/core/src/cross-spawn-spawner.ts`
- `packages/core/src/shell-job.ts`
- `packages/core/test/shell-background.test.ts`
- `packages/core/test/tool-bash.test.ts`
- `packages/opencode/src/index.ts`

## Notes about shutdown

`packages/opencode/src/index.ts` now attempts `AppRuntime.dispose()` before the forced `process.exit()`.
