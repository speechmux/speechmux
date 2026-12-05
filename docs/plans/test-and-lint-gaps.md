# Close the test and lint gaps

Status: not started. Each item is independent; the first is blocking.

Every item below was reproduced on the current tree. Details and exact error text:
[../development/testing.md](../development/testing.md#known-issues).

---

## 1. `plugins/stt/sherpa-onnx` test suite hangs — blocks `make test`

**Component:** `plugins/stt/sherpa-onnx`. **Priority: highest** — it blocks the only
whole-workspace test command.

`tests/test_engine.py::test_force_finalize_emits_final` and `test_force_finalize_calls_reset`
build a bare `MagicMock()` recognizer without setting `is_ready.return_value`.
`_force_finalize()` loops on `while recognizer.is_ready(stream)`, a bare mock call result is
truthy, and the loop never terminates. The `_flush` tests in the same file set
`is_ready.return_value = False` and pass.

Fix: set `mock_recognizer.is_ready.return_value = False` in both tests. Consider a
`conftest` helper that builds a correctly-stubbed recognizer so this cannot recur, and add a
`pytest-timeout` default so a future hang fails instead of stalling.

## 2. `plugins/stt/sherpa-onnx` — 4 tests require a real `sherpa_onnx`

Same component. `test_int16_to_float32_range`, `_zero_bytes`, `_shape_preserved`,
`_odd_bytes_truncated` import `speechmux_plugin_stt_sherpa_onnx.engine` inside the test body
without requesting the `mock_sherpa_onnx` fixture, so they fail with `ModuleNotFoundError`
when the real package is absent — contradicting the conftest's stated premise that
sherpa-onnx is not installed in CI.

Fix: take the fixture, or move `_int16_to_float32` into a module that does not import
`sherpa_onnx`.

## 3. `clients/web/api` has no tests

**Component:** `clients/web`. There is no `tests/` directory, so any `pytest tests/` command for
it fails. Untested: the WebSocket relay in both directions, server-side API-key injection,
bearer-token and `?token=` auth, per-user session limiting, the heartbeat, and relay-error
propagation to the browser.

Add `clients/web/api/tests/` with `pytest` + `pytest-asyncio` against FastAPI's
`TestClient`, with the Core WebSocket mocked.

## 4. `clients/web/web` — components untested, `next lint` deprecated

Same component. Vitest (`npm test`) covers the pure modules under `web/lib/`. Nothing tests the
React side: the session state machine in `app/page.tsx` (Start / Stop / Finishing, capture
errors, reconnect) and the components. Add `@testing-library/react` with a `jsdom`
environment and cover the state transitions the `e2e-test` skill currently checks by hand.

Separately, `npm run lint` warns that `next lint` is removed in Next.js 16; migrate to the
ESLint CLI (`npx @next/codemod@canary next-lint-to-eslint-cli .`).

## 5. `plugins/vad/host` fails `mypy src/`

**Component:** `plugins/vad/host`. One error:

```
service/vad_servicer.py:22: error: Class cannot subclass "VADPluginServicer" (has type "Any")
```

`plugins/stt/host/pyproject.toml` has a `[[tool.mypy.overrides]]` block setting
`ignore_missing_imports = true` for `grpc.*` / `stt_proto.*` / `google.protobuf.*`;
`plugins/vad/host` does not. Copy the block across.

## 6. `ruff check src/` fails in both plugin frameworks

**Components:** `plugins/vad/host`, `plugins/stt/host`. Five findings each under ruff 0.16.5 — `UP037`
(quoted annotations), `I001` (import order), `RUF012` (mutable class-attribute default).
Both pin `ruff>=0.4` with no upper bound, so new rules arrive with new releases.

Fix: apply `ruff check --fix`, annotate the mutable defaults with `ClassVar`, and pin a
ruff upper bound (or a `[tool.ruff] required-version`) so lint results are reproducible.

## 7. Go formatting and lint

**Component:** `core`. `gofmt -l .` reports 29 files, mostly hand-aligned struct-field and
const-block comments. `go vet ./...` is clean. `core/Makefile lint` calls `golangci-lint`,
which is not installed.

Do this as a **standalone commit**, never folded into a feature change: run `gofmt -w .`,
then add a `golangci-lint` config and install instructions so `make lint` is runnable.

## 8. Untested Core packages

**Component:** `core`. `internal/tracing`, `internal/metrics` and `internal/health` have no test
files. Worth pinning: the metric names and label sets (a rename silently breaks
dashboards), the `ok`/`degraded`/`error`/`draining` aggregation rules, and that
`tracing.Init("")` installs the no-op provider.

## 9. `core/Makefile loadtest` help text is stale

**Component:** `core`. It suggests `make -C .. run-dummy`, a workspace target that no longer
exists. Update it to name the dummy config files directly
(`plugins/vad/host/config/vad-dummy.yaml`, `plugins/stt/host/config/inference-dummy.yaml`,
`core/config/plugins-dummy.yaml`).
