# Roadmap

What is not built yet. Each item was verified against the current tree — nothing here is
speculation, and nothing here is already done.

When an item ships, delete it. If it answers a "why is it like this" question, move the
reasoning to an ADR in [../decisions/](../decisions/) instead.

---

## Repository structure

Every component was imported into this repository on 2026-11-24
([ADR 0015](../decisions/0015-monorepo.md)). Left over from that move:

| Item | Where | Detail |
|------|-------|--------|
| `stt-faster-whisper` image predates the directory move | root | After [ADR 0016](../decisions/0016-plugins-and-clients-directories.md) moved the plugins on 2026-12-05, every other image was rebuilt from the new paths (`vad-silero` on 2026-12-06, once the CPU-only torch build brought it from 11.5 GB to 935 MB). `stt-faster-whisper` (3.85 GB) was not: its Dockerfile was checked only as far as the `COPY` steps (built with the install steps removed). Run `make docker-build`, then the [`e2e-test`](../../.codex/skills/e2e-test/SKILL.md) skill |
| STT plugin images keep uv's download cache | `plugins/stt/host`, `plugins/stt/faster-whisper` | `/root/.cache/uv` holds a second copy of every installed wheel: 130 MB in `stt-sherpa`, 298 MB in `stt-faster-whisper`. `plugins/vad/host/Dockerfile` sets `ENV UV_NO_CACHE=1`; the two STT Dockerfiles do not yet |
| `vad-silero` image has no `onnxruntime` | `plugins/vad/silero` | `SileroVADEngine` tries the ONNX backend first, but nothing installs `onnxruntime`, so every start logs a `ModuleNotFoundError` traceback and falls back to TorchScript. Either add the dependency or stop preferring ONNX. The engine also uses `torch` and `torchaudio` directly for tensors and resampling, so ONNX alone would not remove torch from the image |
| Web API port and Tailscale WebSocket port are both 8000 | root | `docker-compose.yml` publishes `client-web-api` on `API_PORT` (8000) and `scripts/remote-access.sh` makes Tailscale listen on `WS_PORT` (8000). Whichever binds second loses: on 2026-11-24, recreating the containers while remote access was on left the API port unpublished (OrbStack logged `bind: address already in use`; `docker ps` still showed the mapping) and the local web client could not connect. Give the two different ports, or make the script fail loudly |
| `proto` and the host frameworks are not published | `proto`, `plugins/vad/host`, `plugins/stt/host` | No tags, no registry. Third-party engines and the hybrid split in ADR 0015 both wait on this. `.github/workflows/proto.yaml` still triggers its package build on `v*.*.*`, which is now a repository-wide tag pattern — switch to a prefixed tag (`proto/v*`) when publishing starts |

## Functional gaps in shipped features

| Item | Where | Detail |
|------|-------|--------|
| `decode_profile` and `task` never reach the STT plugin | `core` | [decode-options-and-task-passthrough.md](decode-options-and-task-passthrough.md) |
| VAD `optimal_frame_ms` is ignored; frame size is hardcoded to 30 ms | `core` | [vad-frame-size-negotiation.md](vad-frame-size-negotiation.md) |

## Findings from end-to-end testing

Surfaced by the [`e2e-test`](../../.codex/skills/e2e-test/SKILL.md) skill on 2026-09-11
and 2026-11-17. Reproduction steps are in that skill; none of these is covered by a unit
test today.

| Item | Where | Detail |
|------|-------|--------|
| Pipeline errors reach clients as ERR3002 | `core` | `ProcessSession` returns `sttErr.ToGRPC()` (a gRPC status error); `transport` then calls `errors.ToErrorSpec(pipelineErr)`, whose `errors.As(*STTError)` fails, so an ERR3004 VAD failure is sent as ERR3002 with `retryable=false`. Return the `*STTError` and convert at the transport boundary, or parse the `ERR####` prefix in `ToErrorSpec` |
| Failed final decode looks like silence | `core` | When the batch final decode fails (ERR2005 in the run above), `batchDecodeEngine` logs a WARN and the session ends cleanly with zero results; the CLI prints "(no speech detected)". A decode failure must surface as an error result or `StreamError` |
| Streaming results carry no timestamps | `core` | WS/gRPC results from `streamingDecodeEngine` have `start_sec = end_sec = 0`; batch results have real values. Derive them from the audio position tracked in `audioRing` |
| `engine_name` missing on the batch path | `core` | `sess.SetEngineUsed` is called only in the streaming branch of `ProcessSession`; batch sessions send `engine_name=""` and the web client shows "auto". Set it from the routed client on the batch path too |
| CLI `--metrics` `text` holds only the last final | `clients/cli` | `commands/_output.py` builds `text` from the last result, not the joined finals (`results: 2, text: " 오늘 날씨가 정말 좋네요"`) |
| Dummy engines are not a `workspace.yaml` profile | root | `make up` cannot start the no-model stack; the dummy configs exist but must be launched by hand. Add `dummy` profiles so the protocol-level E2E needs no models |
| Faster-than-real-time file input loses utterances | `core` | A 30.8 s, 10-sentence WAV sent unpaced to `faster-whisper` returns one final — the last sentence — from `speechmux file`, from the web client with Realtime pacing off, and from the web Batch panel (which always sends unpaced). With `--realtime` / pacing on, all 10 arrive, identical in CLI and web. A 6 s, 2-sentence file is unaffected |
| Core does not exit after SIGTERM | `core` | Found 2026-11-24 with a hand-started dummy stack: Core logs `shutdown complete`, then keeps the HTTP and WebSocket ports open and keeps health-probing until it is signalled again or killed. `gracefulShutdown` returns `nil`, so the `errgroup` context in `Application.Run` is never cancelled and `http.Serve` / `websocket.Serve` never return. `make down` (it kills whatever still listens on the ports) and Docker's stop timeout hide it. Cancel the run context once the drain finishes |
| WebSocket read limit is implicit | `core` | Messages above 32 768 bytes close the connection because `websocket_handler.go` never calls `SetReadLimit`; the limit is the library default, not a setting. Make it explicit (and configurable) and answer with an `ERR####` instead of a bare close |

## Client UX

[client-web-ux.md](client-web-ux.md) — what is still open in the web client after its UI
review (decode profile has no effect, no RTF in the session summary, reconnect without
`resume`, real-microphone verification).

## Test and tooling gaps

[test-and-lint-gaps.md](test-and-lint-gaps.md) — nine items, from a suite that hangs and
blocks `make test` down to a stale Makefile help string.

## Configuration drift

Small, mechanical, but they mislead:

- `deploy/docker/core-docker.yaml` sets `decode.max_pending`, a key that no longer exists
  in `config.DecodeConfig`. The loader ignores it.
- `deploy/docker/core-docker.yaml` is missing `logging.format`,
  `stream.fair_dispatch_max_concurrent` and `stream.fair_dispatch_max_partial_queue`, so
  Docker silently runs the code defaults (`json`, `1`, `0`) rather than the values the
  native config sets.
- `core/config/plugins.yaml` comments reference
  `plugins/stt/host/config/inference-sherpa-onnx.yaml`; the file is `inference-onnx.yaml`.

A comparison script would prevent recurrence: diff the key sets of `core/config/core.yaml`
and `deploy/docker/core-docker.yaml` and fail when they diverge.

## Incomplete engine coverage

- **sherpa-onnx language models.** Only `ko` is configured. The `en` and `ja` entries are
  commented out in `plugins/stt/host/config/inference-onnx.yaml` pending available Zipformer2
  streaming checkpoints. Adding one is config plus a model download, no code.
- **`torch_whisper`.** `plugins/stt/host/config/inference-onnx.yaml` carries a `torch_whisper:`
  engine section, but no `plugins/stt/torch-whisper` directory exists. Either build the
  adapter or remove the dead config section.

## Deliberately unimplemented

Recorded so nobody re-derives them as bugs:

- **`hybrid` endpointing** — Core VAD and engine endpointing cooperating. Rejected at
  config load; **ERR1021** is already reserved for it.
  [ADR 0014](../decisions/0014-endpointing-source.md).
- **Retracting committed text** — an optional `replace_from_offset` / `replaced_text` pair
  on `RecognitionResult` would let the server withdraw a wrong commit. Not scheduled;
  revisit only if operational data shows revisions are frequent.
  [ADR 0006](../decisions/0006-monotonic-committed-text.md).
- **Cancelling in-flight GPU work.** CTranslate2, PyTorch and MLX offer no mid-inference
  cancellation, so a cancelled session's decode runs to completion and the result is
  discarded. Mitigated by `decode_timeout_sec` and `partial_decode_window_sec`. Revisit if
  an engine gains a cancellation token.
- **Kubernetes manifests / Helm chart.** Docker Compose is the deployment
  ([ADR 0012](../decisions/0012-docker-compose-profiles.md)). `/health`, `/metrics` and
  `/admin/reload` are already the endpoints such a manifest would need.
- **Several registered `ERR4xxx` codes have no call site** (model load/unload,
  observability token, model profile). Codes are permanent; leave them registered.
  [ADR 0008](../decisions/0008-error-code-registry.md).
