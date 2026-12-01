# Privacy-hardened local build of OpenCode v2

Base: `anomalyco/opencode`, branch `v2`, commit `f0ed4f6`.
This snapshot is that tree with the changes below committed on top. Everything here is
built and run locally; nothing is published.

Snapshot scope: `.github/workflows/` is intentionally absent — those jobs need upstream
repository secrets and only fail elsewhere. Build scripts still read `.github/TEAM_MEMBERS`,
which is kept.

## Hardening applied

| File | Change |
| --- | --- |
| `packages/cli/src/services/updater.ts` | Update check is hard-skipped — never phones home. |
| `packages/core/src/config/normalize.ts` | `share` is force-set to `"disabled"`. |
| `packages/core/src/session/context.ts` | `selectTitle` returns no selection unless `OPENCODE_ENABLE_TITLE_AGENT` is set — session titles are manual-only by default. |
| `packages/app/src/entry.tsx` | Sentry init hard-off. |
| `packages/app/src/app.tsx` | Sentry capture removed from the error boundary. |
| `packages/app/src/shell/errors/error.tsx` | Sentry fatal-error capture removed. |
| `packages/app/src/shell/updates/highlights.tsx` | Changelog fetch disabled. |
| `packages/desktop/electron-builder.config.ts` | prod appId `ai.opencode.desktop.priv`, productName `OpenCode Priv`, `publish` removed. |

`git apply` form of the same changes: `privacy/opencode-v2-privacy.patch` (8 files).
Not included: `bun.lock` churn caused by a local registry mirror.

## Build

Requires bun 1.4.2.

```sh
~/.bun/bin/bun install
cd packages/cli
OPENCODE_CHANNEL=dev ~/.bun/bin/bun run script/build.ts --single --skip-install
# -> dist/cli-linux-x64/bin/opencode   (version becomes 0.0.0-dev-<YYYYMMDDHHMM>)
```

`OPENCODE_CHANNEL` is not optional. Left unset it falls back to `git branch --show-current`,
which bakes channel `v2` into the binary and breaks the desktop handshake (next section).

Then the desktop app:

```sh
cp dist/cli-linux-x64/bin/opencode ../desktop/resources/opencode-cli
# the version file is the desktop's authority — generate it from the binary:
../desktop/resources/opencode-cli --version | sed 's/.* v//' | tr -d '\n' \
  > ../desktop/resources/opencode-cli.version
cd ../desktop
~/.bun/bin/bun ./scripts/copy-icons.ts prod
~/.bun/bin/bun ./scripts/copy-metainfo.ts prod
~/.bun/bin/bun x electron-vite build                 # keep OPENCODE_CHANNEL unset here
OPENCODE_CHANNEL=prod ~/.bun/bin/bun x electron-builder --linux AppImage \
  --config electron-builder.config.ts
```

## Service handshake — the two gates the GUI needs

The desktop main process waits on a background sidecar before the renderer leaves its
startup screen. Two things must agree, or the UI hangs for 120 s (`promiseTimeout` in
`packages/client/src/service-timing.ts`) and then times out:

1. **Registration file name.** `packages/client/src/promise/service.ts` always polls
   `$XDG_STATE_HOME/opencode/service.json`, while `packages/cli/src/services/service-config.ts`
   names the file after the CLI's baked channel: `latest`/`dev`/`beta`/`next` map to
   `service.json`, anything else to `service-<channel>.json`. A channel-`v2` CLI therefore
   registers `service-v2.json`, which the desktop never reads.
2. **Version string.** `packages/desktop/src/main/service/desktop-cli.ts` reads
   `resources/opencode-cli.version` and passes it to `ensure({ version })`, compared for
   exact equality. A stale hand-written version triggers the same stall through
   version-mismatch replacement. Check with `opencode --version`.

## Keep the desktop bundle on the dev channel

`packages/desktop/src/main/constants.ts` maps runtime channel `prod` to
`APP_ID ai.opencode.desktop` — the v1 install's userData directory — and sets
`UPDATER_ENABLED = packaged && channel !== "dev"`. Building the renderer/main with
`OPENCODE_CHANNEL=prod` would collide with v1's config *and* re-enable the auto-updater.
Only electron-builder packaging needs `prod` (for appId and product name), so
`electron-vite build` stays unset. Runtime identity therefore is
`ai.opencode.desktop.dev` with userData `~/.config/ai.opencode.desktop.dev`.

The patch does not change that mapping. If you ever switch the runtime channel to `prod`,
patch `APP_ID` to a private id at the same time.

## Titles and compaction

Titles are manual-only, gated in source, so no title request is sent regardless of config.
`~/.config/opencode/opencode.v2.jsonc` additionally disables the `title` agent, which keeps
it out of the agent registry. Rename via the GUI tab menu (Rename) or TUI `/rename <title>`;
the empty-string branch of that route is a no-op by design.

The gate is a runtime flag (`OPENCODE_ENABLE_TITLE_AGENT`) rather than a literal `true`
because a literal makes the remainder of `selectTitle` unreachable, and TypeScript drops
narrowing in unreachable code — `bun run check`, which the husky pre-push hook runs, fails.

Compaction follows the session's own model — v2 has no separate small-model knob — so
`"compaction": {"auto": false}` would suppress both the automatic summary and the
post-overflow self-heal. It is left at its default here.

## Runtime files outside this repo

- `~/.config/opencode/opencode.v2.jsonc` — loaded through `OPENCODE_CONFIG` by the CLI
  wrapper and by the desktop launcher. Local llama.cpp provider on `127.0.0.1:8080`,
  `update: disable`, `share: disabled`, title agent disabled.
- `~/.local/state/opencode/service.json` — sidecar registration, shared by TUI and GUI.
- `~/.config/opencode/service.json` — sidecar service config (hostname/port/password).
- `~/.config/ai.opencode.desktop.dev/cli/<version>/opencode-cli` — per-version staging
  copy made by the desktop app; old directories can be deleted.
- `~/Applications/OpenCode-Priv/` — extracted AppImage (runs without libfuse2; Ubuntu
  22.04 ships fuse3 only, so the menu entry points at `AppRun` rather than the `.AppImage`).

## Verifying a build

```sh
# channel/file naming
opencode --version                     # must equal resources/opencode-cli.version
ls ~/.local/state/opencode/            # service.json, not service-v2.json

# handshake, after launching the app
grep -E "background service (starting|ready)" ~/.config/ai.opencode.desktop.dev/logs/*/main.log | tail

# titles are gone from the registry, and no title request is attempted
curl -s -u "opencode:$PASSWORD" http://127.0.0.1:49374/api/agent | grep -o '"id":"[^"]*"'
```

`$PASSWORD` comes from `~/.local/state/opencode/service.json`.
