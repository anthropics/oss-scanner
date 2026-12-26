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
      bash ca-certificates curl git nodejs npm \
    && rm -rf /var/lib/apt/lists/* \
    && git config --global protocol.file.allow always

# libmsquic is needed by the MsQuic, WebTransport and WebPlatform tests. It comes from packages.microsoft.com
# when the distribution does not ship it. The other tests do not need it, so a failure only prints a warning.
RUN . /etc/os-release \
    && (apt-get update && apt-get install -y --no-install-recommends libmsquic \
        || (curl -fsSL -o /tmp/packages-microsoft-prod.deb "https://packages.microsoft.com/config/${ID}/${VERSION_ID}/packages-microsoft-prod.deb" \
            && dpkg -i /tmp/packages-microsoft-prod.deb \
            && apt-get update && apt-get install -y --no-install-recommends libmsquic) \
        || echo "WARNING: libmsquic is not installed") \
    && rm -rf /var/lib/apt/lists/* /tmp/packages-microsoft-prod.deb

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The SDK is the one global.json pins, so the image follows the SDK updates of the repository without a change here.
# It contains the .NET 11 runtimes, the only ones the build below needs.
RUN curl -fsSL https://dot.net/v1/dotnet-install.sh -o /usr/local/bin/dotnet-install.sh \
    && chmod +x /usr/local/bin/dotnet-install.sh \
    && dotnet-install.sh --jsonfile /src/global.json --install-dir /usr/share/dotnet \
    && dotnet --info

# Building every project of the repository for net11.0 and net10.0 needs more than 70 GB of disk, as each test
# project copies all its dependencies, and does not fit in the build time. So the image is smaller than CI's build:
#  - only net11.0: every project targets $(LatestTargetFrameworks), $(LatestTargetFrameworksWindows) or
#    $(MinimumTargetFramework), which are overridden;
#  - the dependencies copied to the output folders are hard links to the NuGet cache and obj/ instead of copies;
#  - the analyzers do not run: they take most of the compilation time and change nothing in the binaries (source
#    generators still run);
#  - the public API files of ref/ are neither generated nor verified, as they list the net10.0 API too.
# MSBuild reads Directory.Build.rsp for every build under /src, so a later `dotnet build` uses the same settings.
# The target frameworks are also restore properties: `dotnet build` passes -restoreProperty switches, and then the
# restore ignores the -p ones.
RUN <<'SETUP'
cat > /src/Directory.Build.rsp <<'RSP'
-p:LatestTargetFrameworks=net11.0
-p:LatestTargetFrameworksWindows=net11.0-windows
-p:MinimumTargetFramework=net11.0
-restoreProperty:LatestTargetFrameworks=net11.0
-restoreProperty:LatestTargetFrameworksWindows=net11.0-windows
-restoreProperty:MinimumTargetFramework=net11.0
-p:RunAnalyzers=false
-p:PublicApiGeneratorGenerateOnBuild=false
-p:PublicApiGeneratorVerifyNoChangeOnBuild=false
-p:CreateHardLinksForCopyLocalIfPossible=true
-p:CreateHardLinksForCopyFilesToOutputDirectoryIfPossible=true
-p:CreateHardLinksForAdditionalFilesIfPossible=true
-p:CreateHardLinksForCopyAdditionalFilesIfPossible=true
RSP
# The libraries, their tests and their fuzz targets: not benchmarks/, samples/ or tools/ (except the projects the
# others reference). Like eng/build.proj, it leaves out the WPF and Windows Forms tests, which cannot run on Linux.
# It also leaves out the tests of tools/Meziantou.Framework.Geo.Maps.Tool, which builds Geo and Geo.Maps for net10.0.
cat > /src/eng/oss-scanner.proj <<'PROJ'
<Project Sdk="Microsoft.Build.Traversal">
  <ItemGroup>
    <ProjectReference Include="../src/**/*.*proj;../tests/**/*.*proj;../fuzz/**/*.*proj" />
    <ProjectReference Remove="../tests/Meziantou.Framework.WPF.Tests/Meziantou.Framework.WPF.Tests.csproj" />
    <ProjectReference Remove="../tests/Meziantou.Framework.Threading.Windows.Tests/Meziantou.Framework.Threading.Windows.Tests.csproj" />
    <ProjectReference Remove="../tests/Meziantou.Framework.Geo.Maps.Tool.Tests/Meziantou.Framework.Geo.Maps.Tool.Tests.csproj" />
  </ItemGroup>
</Project>
PROJ
SETUP

RUN dotnet build eng/oss-scanner.proj -graph -mt --configuration Debug \
    && dotnet build-server shutdown \
    && du -sh /src/artifacts /root/.nuget/packages

# mfx-test runs the tests of one or more projects without restoring or building them again, for example:
#   mfx-test tests/Meziantou.Framework.Csv.Tests
#   mfx-test fuzz/Meziantou.Framework.Csv.Fuzz      (replays the seeds and regressions of the fuzz targets)
# With no argument, it runs the tests of a few parsers.
RUN <<'SETUP'
cat > /usr/local/bin/mfx-test <<'SCRIPT'
#!/usr/bin/env bash
set -uo pipefail
cd /src
if [ "$#" -eq 0 ]; then
  set -- tests/Meziantou.Framework.Csv.Tests tests/Meziantou.Framework.Toml.Tests tests/Meziantou.Framework.Uri.Tests \
         tests/Meziantou.Framework.HtmlSanitizer.Tests tests/Meziantou.Framework.Http.Htpasswd.Tests
fi
status=0
for project in "$@"; do
  timeout 900 dotnet test --project "$project" --no-build --configuration Debug --framework net11.0 || status=1
done
dotnet build-server shutdown > /dev/null 2>&1
exit "$status"
SCRIPT
chmod +x /usr/local/bin/mfx-test
SETUP

# Run a few cheap tests to check the image, without failing the build on a test failure.
RUN mfx-test || echo "WARNING: some tests failed"

CMD ["bash"]
