# 0016 — Plugins and clients are grouped; a host sits beside its engines

Status: Accepted. Amends the directory layout in [0015](0015-monorepo.md).

## Context

[ADR 0015](0015-monorepo.md) imported every component at the path it had occupied in the
old workspace, so the repository root held ten sibling directories named after the former
repositories: `plugin-vad`, `plugin-vad-silero`, `plugin-stt`, `plugin-stt-sherpa-onnx`,
and so on. Grouping was carried by name prefixes alone, and every new engine added one
more top-level directory.

The obvious nesting — engines inside their host framework's directory
(`plugins/vad/silero` under a `plugins/vad` that is itself the host package) — has three
costs. `plugins/stt/faster-whisper/Dockerfile` copies the whole host directory into its
image, so it would carry every other engine's source and model files, and any engine
change would invalidate its cache. Extracting the host with
`git filter-repo --subdirectory-filter` would drag every engine with it, which is what
0015's invariants exist to prevent. And the host's own `src/`, `tests/`, `config/` and
`templates/` would sit among engine directories, so tooling would have to tell them apart.

## Decision

```
proto/   core/
plugins/vad/host/        plugins/vad/silero/
plugins/stt/host/        plugins/stt/sherpa-onnx/
                         plugins/stt/mlx-whisper/
                         plugins/stt/faster-whisper/
clients/web/             clients/cli/
```

- `plugins/<kind>/host/` is the host framework: the package that owns the gRPC server and
  loads an engine. Every other directory under `plugins/<kind>/` is one engine adapter.
  The host is a **sibling** of its engines, not their parent.
- `clients/` holds the two clients. `proto/` and `core/` stay at the root.
- Only directories moved. Python package names (`speechmux-plugin-stt-sherpa-onnx`, …),
  module names, entry points, Docker service and image names, and Go module paths are
  unchanged.

| Before | After |
|--------|-------|
| `plugin-vad` | `plugins/vad/host` |
| `plugin-vad-silero` | `plugins/vad/silero` |
| `plugin-stt` | `plugins/stt/host` |
| `plugin-stt-sherpa-onnx` | `plugins/stt/sherpa-onnx` |
| `plugin-stt-mlx-whisper` | `plugins/stt/mlx-whisper` |
| `plugin-stt-faster-whisper` | `plugins/stt/faster-whisper` |
| `client-web` | `clients/web` |
| `client-cli` | `clients/cli` |

ADRs 0001–0015 keep the names they were written with; read them through this table.

## Rationale

- The root shows what the system is made of — contract, Core, plugins, clients — instead
  of a list that grows with every engine.
- Host and engines as siblings keeps all three invariants of 0015 literally true: each
  engine and each host is still one self-contained directory that can be extracted,
  packaged or copied into an image on its own.
- "Everything under `plugins/<kind>/` except `host` is an engine" is a rule a `Makefile`
  can apply without a list (`ENGINE_DIRS`), so adding an engine is still adding a
  directory.
- `proto/` and `core/` did not move, so `core/go.mod`'s `replace => ../proto` and the
  proto CI workflow are untouched.

## Consequences

- Paths are one or two levels deeper. Plugin `Makefile`s default to `VENV ?= ../../../.venv`,
  and links from a plugin's documents to `docs/` start with `../../../`.
- `plugins/stt/faster-whisper/pyproject.toml` points its `[tool.uv.sources]` entry at
  `../host`, and its Dockerfile reproduces that sibling layout under `/tmp/stt/`.
- `git log -- plugins/stt/host` stops at the move; use `git log --follow` on a file to
  reach the history imported in 0015. The move is its own commit, with no content
  changes, so every file is detected as a rename.
- The README notices in the archived component repositories link to
  `speechmux/speechmux/tree/main/<old name>`. Except for `proto` and `core`, those links
  no longer resolve.
- A directory named `host` under `plugins/<kind>/` is reserved; an engine cannot be called
  `host`.
