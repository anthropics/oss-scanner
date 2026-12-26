FROM python:3.12-slim
COPY . /src
WORKDIR /src
RUN python -m pip install --no-cache-dir '.[test]' && python -m pytest -q
