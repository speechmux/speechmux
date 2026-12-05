# Build context: workspace root (required for proto/ and plugins/stt/sherpa-onnx/).
FROM python:3.13-slim
WORKDIR /app

# libgomp1 is required by sherpa-onnx (OpenMP runtime).
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir uv

# Install plugins/stt/host framework dependencies from lockfile (cached layer).
COPY plugins/stt/host/pyproject.toml plugins/stt/host/uv.lock ./
RUN uv sync --frozen --no-dev

# Install proto and sherpa-onnx engine adapter AFTER sync so sync does not remove them.
# plugins/stt/sherpa-onnx pulls in sherpa-onnx as a dependency.
COPY proto/gen/python/ /tmp/proto/
COPY plugins/stt/sherpa-onnx/ /tmp/stt/sherpa-onnx/
RUN uv pip install /tmp/proto/ /tmp/stt/sherpa-onnx/

# Install plugins/stt/host source in editable mode.
COPY plugins/stt/host/src/ src/
RUN uv pip install --no-deps -e .

# Models are mounted at /models at runtime — no model files baked into the image.
VOLUME ["/models"]

EXPOSE 50061

ENTRYPOINT ["uv", "run", "python", "-m", "speechmux_plugin_stt.main"]
CMD ["--config", "/etc/speechmux/inference.yaml"]
