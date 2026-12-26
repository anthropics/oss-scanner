FROM python:3.12-slim
WORKDIR /src
COPY . /src
RUN pip install --no-cache-dir -r requirements.txt 2>/dev/null || pip install --no-cache-dir fastapi uvicorn pydantic httpx 2>/dev/null || true
