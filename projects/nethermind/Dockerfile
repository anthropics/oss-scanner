FROM mcr.microsoft.com/dotnet/sdk:11.0.101-resolute@sha256:6a14ece77c00a311b43289dd63ba7ae5aec70242374648fb9c32e629a1434f7d

ENV DOTNET_CLI_TELEMETRY_OPTOUT=1 \
    DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates git python3 build-essential cmake pkg-config libsnappy-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN dotnet restore src/Nethermind/Nethermind.slnx --locked-mode \
    && dotnet build src/Nethermind/Nethermind.slnx -c Release --no-restore
