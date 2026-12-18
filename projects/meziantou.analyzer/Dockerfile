# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/dotnet/runtime-deps:11.0

ENV DOTNET_ROOT=/usr/share/dotnet \
    PATH=/usr/share/dotnet:$PATH \
    DOTNET_CLI_TELEMETRY_OPTOUT=1 \
    DOTNET_NOLOGO=1 \
    DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 \
    DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true \
    NUGET_XMLDOC_MODE=skip \
    MSBUILDDISABLENODEREUSE=1

RUN apt-get update && apt-get install -y --no-install-recommends \
      bash ca-certificates curl git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The SDK is the one global.json pins, so the image follows the SDK updates of the repository without a change here.
RUN curl -fsSL https://dot.net/v1/dotnet-install.sh -o /usr/local/bin/dotnet-install.sh \
    && chmod +x /usr/local/bin/dotnet-install.sh \
    && dotnet-install.sh --jsonfile /src/global.json --install-dir /usr/share/dotnet \
    && dotnet --info

# Build the analyzers and code fixers for every supported Roslyn version (roslyn5.0, roslyn5.6, roslyn5.9),
# their tests, the fuzz harness, and the documentation generator.
RUN dotnet build Meziantou.Analyzer.slnx --configuration Debug \
    && dotnet build-server shutdown

# ma-test runs the tests without restoring or building them again. Pass the Roslyn version as the first argument
# (default roslyn5.9), and any other argument to the test runner, for example:
#   ma-test roslyn5.9 --filter-class "*UseStringComparerAnalyzerTests"
RUN <<'SETUP'
cat > /usr/local/bin/ma-test <<'SCRIPT'
#!/usr/bin/env bash
set -uo pipefail
cd /src
roslyn="${1:-roslyn5.9}"
[ "$#" -gt 0 ] && shift
timeout 1200 dotnet test --project "tests/Meziantou.Analyzer.Test/Meziantou.Analyzer.Test.${roslyn}.csproj" \
  --no-build --configuration Debug "$@"
status=$?
dotnet build-server shutdown > /dev/null 2>&1
exit "$status"
SCRIPT
chmod +x /usr/local/bin/ma-test
SETUP

# The tests download the reference assemblies and the NuGet packages of the code they analyze on their first run
# (Microsoft.CodeAnalysis.Testing and tests/Meziantou.Analyzer.Test/Harness/NuGetPackages.cs). Run them once here,
# while the network is available, so they are cached for the offline scan. A failing test does not fail the build.
RUN ma-test roslyn5.9 || echo "WARNING: some tests failed"

CMD ["bash"]
