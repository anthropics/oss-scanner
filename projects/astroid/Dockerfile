FROM python:3.13-bookworm
ENV PIP_DISABLE_PIP_VERSION_CHECK=1

RUN python -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY . /src
WORKDIR /src

RUN pip install --upgrade pip && pip install -e . --group test

RUN python -m pytest tests -q || echo "WARNING: pytest reported failures"
