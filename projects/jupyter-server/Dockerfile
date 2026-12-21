# Jupyter Server installed from source the way its CI installs it (pip with the test extra), with pandoc for the
# nbconvert handler tests, which skip themselves without it.
FROM python:3.13-bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git nodejs npm pandoc \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The build hook runs npm to copy the Bootstrap CSS into jupyter_server/static/style. The test extra brings
# ipykernel and pytest-jupyter.
RUN pip install --upgrade pip \
    && pip install -e ".[test]" \
    && test -s jupyter_server/static/style/bootstrap.min.css

# Run the authentication tests so you know the image works, but do not let a failing test abort the build.
RUN python -m pytest -q -p no:cacheprovider tests/auth tests/base \
    || echo "WARNING: the auth and base tests reported failures"
