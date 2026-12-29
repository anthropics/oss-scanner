FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
#ENV CMAKE_BUILD_PARALLEL_LEVEL=4

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      git \
      libgomp1 \
      python3-dev \
      python3-venv \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/medpython-venv
ENV PATH="/opt/medpython-venv/bin:${PATH}"

RUN python -m pip install --no-cache-dir --upgrade \
        pip setuptools wheel cmake swig numpy requests

COPY . /src
WORKDIR /src

# Build python extension - mainly development and exploration of new models

RUN python -m pip install -v --no-cache-dir --no-build-isolation ./Internal/MedPyExport/generate_binding
RUN python -m pip check && python -c "import med; med.Model(); med.PidRepository(); print(med.__file__); print(med.Global.version_info)"

# build AlgoMarker shared library for production usage:
RUN ./Internal/AlgoMarker/full_build.sh

RUN python -c "import ctypes; ctypes.CDLL('/src/Internal/AlgoMarker/Linux/Release/libdyn_AlgoMarker.so')"

# Run the full integration test in a fresh container - it uses small public dataset.
# python tests/run_medpy_test.py