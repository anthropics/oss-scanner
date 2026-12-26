FROM python:3.12-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    CFLAGS="-g -fno-omit-frame-pointer" \
    CXXFLAGS="-g -fno-omit-frame-pointer" \
    SKBUILD_CMAKE_BUILD_TYPE=RelWithDebInfo

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential clang git ninja-build \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Install the build backend and test/fuzz tools into the image, so the C++
# extension can be rebuilt offline with `pip install --no-build-isolation -e .`.
RUN python -m pip install --no-cache-dir \
      "scikit-build-core>=0.11" "cmake>=3.26" "nanobind==2.15.0" "protobuf==6.31.1" \
      pytest parameterized atheris

# Build with debug info and frame pointers (see ENV above).
RUN python -m pip install --no-cache-dir --no-build-isolation -v -e '.[reference]'

# Run the cheap tests so we know the image works; a failing test on main must
# not abort the build.
RUN python -m pytest -q \
      tests/python/checker_test.py \
      tests/python/external_data_test.py \
      tests/python/shape_inference_test.py \
      tests/python/version_converter_test.py \
    || echo "WARNING: pytest reported failures"
