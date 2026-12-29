FROM python:3.15-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN python -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY . /src
WORKDIR /src

RUN pip install --upgrade pip \
    && { git describe --tags >/dev/null 2>&1 || export SETUPTOOLS_SCM_PRETEND_VERSION=0.0.0; } \
    && pip install -e '.[uv]' --group test \
    && pip wheel --no-deps --wheel-dir /opt/wheels .

# Some tests expect a read-only directory to refuse writes, which root's CAP_DAC_OVERRIDE would bypass.
RUN setpriv --bounding-set=-dac_override --inh-caps=-dac_override python -m pytest tests -q -n auto
