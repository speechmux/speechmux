# Build context: workspace root (required for proto/ and plugins/stt/host/).
# Requires: nvidia-container-toolkit on the host; CUDA 12.4+ driver.
FROM nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04
WORKDIR /app

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-dev python3-venv python3-pip \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --no-cache-dir uv

# Install plugins/stt/host framework base dependencies from lockfile (cached layer).
# Reuses plugins/stt/host's uv.lock — faster-whisper does not need a separate lockfile.
COPY plugins/stt/host/pyproject.toml plugins/stt/host/uv.lock ./
RUN uv sync --frozen --no-dev

# Install proto package and faster-whisper engine adapter.
# plugins/stt/host is copied to /tmp/stt/host so that the [tool.uv.sources] path reference
# in plugins/stt/faster-whisper/pyproject.toml (../host) resolves correctly.
COPY proto/gen/python/ /tmp/proto/
COPY plugins/stt/host/ /tmp/stt/host/
COPY plugins/stt/faster-whisper/ /tmp/stt/faster-whisper/
RUN uv pip install /tmp/proto/ /tmp/stt/faster-whisper/

# Re-install plugins/stt/host source in editable mode so imports resolve to /app/src/.
COPY plugins/stt/host/src/ src/
RUN uv pip install --no-deps -e .

# Models are mounted at /models at runtime — no model files baked into the image.
VOLUME ["/models"]

EXPOSE 50062

ENTRYPOINT ["uv", "run", "python3", "-m", "speechmux_plugin_stt.main"]
CMD ["--config", "/etc/speechmux/inference.yaml"]
