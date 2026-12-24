FROM python:3.12-slim-bookworm

RUN apt-get update && apt-get install -y --no-install-recommends \
        gcc git libpq-dev postgresql-client \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src
ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_PYTHON_DOWNLOADS=never \
    PATH="/opt/venv/bin:$PATH"
RUN python -m pip install --no-cache-dir "uv==$(cat .uv-version)" \
    && uv sync --frozen --group dev --no-cache
