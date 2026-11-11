# Development

## Layout

| Path | Purpose |
|---|---|
| `shell.qml`, `surface/` | window, panes, dialogs and panels |
| `data/` | QML singletons bridging the backend (Backend, Ui, Jobs, Preview) |
| `components/`, `theme/`, `config/` | shared widgets, pywal theme, settings |
| `backend/hyprtk_file_manager/` | Python: listing, ops, journal/undo, search, preview, trash, places, network, Open With, RPC, CLI |
| `tests/`, `scripts/` | local test suite and QA/perf scripts |

Planning docs, QA notes, tests and benchmarks are development-only: they are
git-ignored and never included in release or vendored snapshots. Keep them
local to run them.

## Local workflow

```sh
make run     # launch from the source tree
make test    # Python unit tests (maintainer-local tests/)
make qa      # tests + syntax + perf budget + installer round-trip
```

The public repository contains runtime sources only. `tests/`, `scripts/qa.sh`,
planning docs and benchmarks are maintainer-local and git-ignored, so `make
test`/`make qa` are only available where that material exists.

`make run` sets `QT_QPA_PLATFORMTHEME=gtk3`; without it Qt cannot resolve icons.

## Architecture notes

- The listing is asynchronous and virtualized; the Python backend serves
  JSON-lines RPC over stdio (`hyprtk-fm serve`).
- Undo/redo is journaled; operations go through a job manager with progress and
  conflict events.
- Open With uses Gio application lookup, with a `.desktop` parser fallback when
  PyGObject is unavailable.
- The settings dialog and context menu editor persist through the same config
  RPC; view changes trigger a debounced save.

## Release / vendor flow

The standalone repository is the source of truth. A release:

1. Commit and tag `vX.Y.Z`; push `main` and the tag.
2. Vendor the runtime tree into the bar (`vendor/hyprtk-file-manager/`) with
   tests/planning excluded, bump the bar version, and push.
3. Sync the merged installer copy and re-vendor the bar.
4. Run the installer dry-run gate, publish the suite to dotfiles, tag it, and
   fast-forward live.

All file-manager copies (standalone, bar vendor, merged installer) must carry
the same version and be byte-identical.

## Gotchas

- QML positioners ignore child `x`; use `leftPadding` for alignment.
- Request icon sources at 64px so Papirus full-color variants are used at every
  display size.
- Never mount the SMB server root; enumerate shares then mount one.
- Eject unmounts only; do not add power-off.
