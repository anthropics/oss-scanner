FROM python:3.12-bookworm

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential clang git ninja-build \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN python -m pip install --no-cache-dir -e '.[reference]' pytest parameterized

# Keep the checkout and its editable build available for further investigation.
RUN python -m pytest -q \
      tests/python/checker_test.py \
      tests/python/external_data_test.py \
      tests/python/shape_inference_test.py \
      tests/python/version_converter_test.py
