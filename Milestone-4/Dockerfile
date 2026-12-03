# Reuses the already-built Milestone 4 dependency image, so PyTorch/CUDA and Python packages are not rebuilt.
FROM franchiseops-ai:milestone4

USER root
RUN mkdir -p /app && find /app -mindepth 1 -maxdepth 1 -exec rm -rf {} +
WORKDIR /app
COPY app/ /app/

ENV APP_KIND=Franchise \
    APP_DATA_DIR=/data \
    HF_HOME=/hf_cache \
    HUGGINGFACE_HUB_CACHE=/hf_cache/hub \
    TRANSFORMERS_CACHE=/hf_cache/transformers \
    KB_DRIVE_DIR=/knowledge_base \
    TOKENIZERS_PARALLELISM=false \
    PYTHONUNBUFFERED=1 \
    TZ=Asia/Kolkata

RUN mkdir -p /data /hf_cache /knowledge_base \
    && chown -R franchiseops:franchiseops /app /data /hf_cache

USER franchiseops
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=8s --start-period=180s --retries=5 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/health', timeout=5)" || exit 1

# Run the notebook-generated FastAPI application directly (no Jupyter server).
ENTRYPOINT []
CMD ["python", "-m", "uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8000", "--log-level", "info"]
