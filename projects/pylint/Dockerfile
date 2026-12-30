FROM python:3.13-bookworm
ENV PIP_DISABLE_PIP_VERSION_CHECK=1

# graphviz: pyreverse and import graphs. enchant: the spelling checker.
RUN apt-get update && apt-get install -y --no-install-recommends \
      graphviz libenchant-2-2 hunspell-en-us \
    && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY . /src
WORKDIR /src

# requirements_test_min.txt installs pylint itself in editable mode, and pins astroid.
RUN pip install --upgrade pip && pip install -r requirements_test.txt

RUN python -m pytest tests -q || echo "WARNING: pytest reported failures"
