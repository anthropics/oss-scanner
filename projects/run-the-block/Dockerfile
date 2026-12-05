# Builds Run the Block (Python, FastAPI) and runs its test suite.
# The scanner builds this with the repository as the build context. Network is available only during this build.
FROM python:3.12-slim-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates build-essential git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Every dependency is fetched here, because the audit runs offline.
RUN pip install -r requirements.txt

# The tests use a synthetic street grid (rtb.data.synthetic_city), so they need no database and no internet.
# A failing test must not abort the build.
RUN python -m pytest -q || echo "WARNING: pytest reported failures"
