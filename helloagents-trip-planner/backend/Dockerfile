FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_TOOL_DIR=/opt/uv/tools \
    UV_TOOL_BIN_DIR=/opt/uv/bin \
    UV_CACHE_DIR=/opt/uv/cache \
    PATH="/usr/local/bin:/opt/uv/bin:/home/appuser/.local/bin:${PATH}"

WORKDIR /app

RUN sed -i 's|deb.debian.org|mirrors.aliyun.com|g' /etc/apt/sources.list.d/debian.sources \
    && apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt \
    && mkdir -p "${UV_TOOL_DIR}" "${UV_TOOL_BIN_DIR}" "${UV_CACHE_DIR}" \
    && UV_DEFAULT_INDEX="https://pypi.tuna.tsinghua.edu.cn/simple" \
       uv tool install amap-mcp-server --with "pydantic<2.10" --with "mcp<2.0.0"

COPY . .
RUN useradd --create-home --shell /bin/bash appuser \
    && chown -R appuser:appuser /app /opt/uv
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD curl -sf http://127.0.0.1:8000/health || exit 1

CMD ["/usr/local/bin/uvicorn", "app.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
