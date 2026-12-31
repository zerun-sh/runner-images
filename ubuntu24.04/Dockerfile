# The runner version: GitHub's image below, and the source our build patches.
ARG RUNNER_VERSION=2.339.1
# The zerun-relay release on downloads.zerun.sh, or "latest".
ARG ZERUN_RELAY_VERSION=latest

FROM docker/compose-bin:v5.8.1 AS compose

# GitHub's runner, built from its release tag with runner/results-url.patch:
# when ZERUN_RESULTS_URL is set, steps get it as ACTIONS_RESULTS_URL, so their
# cache calls reach zerun-relay. Without it, the runner does what GitHub's
# does. A patch that no longer applies fails the build, and hosts keep the
# image they have.
FROM --platform=$BUILDPLATFORM ubuntu:24.04 AS runner
ARG RUNNER_VERSION
ARG TARGETARCH
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git \
    && rm -rf /var/lib/apt/lists/*
RUN git clone --quiet --depth 1 --branch "v$RUNNER_VERSION" https://github.com/actions/runner /runner
COPY runner/results-url.patch /tmp/
RUN git -C /runner apply --verbose /tmp/results-url.patch
WORKDIR /runner/src
ENV DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_NOLOGO=1 DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1 PATH=/dotnet:$PATH
# The SDK the runner pins in global.json.
RUN sdk=$(sed -n 's/.*"version": *"\([^"]*\)".*/\1/p' global.json) \
    && bash Misc/dotnet-install.sh --version "$sdk" --install-dir /dotnet --no-path
# The last check finds the patch in the build; .NET keeps string literals in
# UTF-16.
RUN case "$TARGETARCH" in amd64) rid=linux-x64 ;; arm64) rid=linux-arm64 ;; *) exit 1 ;; esac \
    && dotnet msbuild -nologo -t:layout -p:PackageRuntime="$rid" -p:BUILDCONFIG=Release -p:RunnerVersion="$RUNNER_VERSION" ./dir.proj \
    && test -f ../_layout/bin/Runner.Worker.dll \
    && grep -aqP 'Z\x00E\x00R\x00U\x00N\x00_\x00R\x00E\x00S\x00U\x00L\x00T\x00S\x00_\x00U\x00R\x00L' ../_layout/bin/Runner.Worker.dll

# zerun-relay and zerun-job, checked against the release's SHA256SUMS.
FROM --platform=$BUILDPLATFORM ubuntu:24.04 AS relay
ARG TARGETARCH
ARG ZERUN_RELAY_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
RUN set -eu; mkdir /out; base=https://downloads.zerun.sh/relay; version=$ZERUN_RELAY_VERSION; \
    if [ "$version" = latest ]; then \
        version=$(curl -fsSL "$base/latest"); \
    fi; \
    file="zerun-relay-${version#v}-linux-$TARGETARCH.tar.gz"; \
    cd /tmp; \
    curl -fsSLO "$base/$version/$file"; \
    curl -fsSLO "$base/$version/SHA256SUMS"; \
    grep "  $file\$" SHA256SUMS | sha256sum -c -; \
    tar -xzf "$file" -C /out zerun-relay zerun-job; \
    grep -aq blob-host /out/zerun-relay || { echo "zerun-relay $version has no -blob-host, which zerun-relay.service passes."; exit 1; }; \
    grep -aq "too slow with an image" /out/zerun-relay || { echo "zerun-relay $version does not serve images, for which Docker asks it."; exit 1; }

FROM ghcr.io/actions/actions-runner:${RUNNER_VERSION}
ARG RUNNER_VERSION

# Tells the host's agent that the image has zerun-job, and for which runner: with
# agent.faststart the agent signs in to GitHub as this version.
LABEL sh.zerun.faststart=$RUNNER_VERSION

USER root

RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg -o /usr/share/keyrings/githubcli.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/githubcli.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/githubcli.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        dbus \
        gh \
        git-lfs \
        iproute2 \
        iptables \
        openssh-client \
        pkg-config \
        python3-pip \
        python3-venv \
        rsync \
        systemd-sysv \
        udev \
        wget \
        xz-utils \
        zip \
        zstd \
    && rm -rf /var/lib/apt/lists/*

COPY --from=compose /docker-compose /usr/local/lib/docker/cli-plugins/docker-compose
COPY --from=runner /runner/_layout/bin /tmp/runner-bin
COPY --from=relay /out/ /usr/local/bin/
COPY rootfs/ /
# Not in rootfs, whose COPY would make root the owner of /home/runner.
COPY --chown=runner:runner docker/ /home/runner/.docker/

# Our build of the runner replaces GitHub's build of the same version.
# The apt timers would lock apt while a job installs packages. Without the
# .updated files, systemd rebuilds its caches at every boot.
RUN rm -rf /home/runner/bin \
    && mv /tmp/runner-bin /home/runner/bin \
    && chown -R runner:runner /home/runner/bin \
    && systemctl enable docker.socket docker.service zerun-network.service zerun-relay.service zerun-runner.service \
    && systemctl mask apt-daily.timer apt-daily-upgrade.timer e2scrub_reap.service \
    && install -d -o runner -g runner /opt/hostedtoolcache \
    && : > /etc/machine-id \
    && touch /etc/.updated /var/.updated
