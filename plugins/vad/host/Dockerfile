# Build context: workspace root (required for proto/ and plugins/vad/silero/).
FROM python:3.13-slim
WORKDIR /app

RUN pip install --no-cache-dir uv

# Install plugins/vad/host framework dependencies from lockfile (cached layer).
COPY plugins/vad/host/pyproject.toml plugins/vad/host/uv.lock ./
RUN uv sync --frozen --no-dev

# Install proto and Silero engine AFTER sync so sync does not remove them.
# plugins/vad/silero pulls in torch/torchaudio/silero-vad as dependencies.
COPY proto/gen/python/ /tmp/proto/
COPY plugins/vad/silero/ /tmp/vad/silero/
RUN uv pip install /tmp/proto/ /tmp/vad/silero/

# Install plugins/vad/host source in editable mode.
COPY plugins/vad/host/src/ src/
RUN uv pip install --no-deps -e .

EXPOSE 50060

ENTRYPOINT ["uv", "run", "python", "-m", "speechmux_plugin_vad.main"]
CMD ["--config", "/etc/speechmux/vad.yaml"]
