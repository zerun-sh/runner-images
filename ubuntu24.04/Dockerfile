FROM docker/compose-bin:v5.8.1 AS compose

FROM ghcr.io/actions/actions-runner:2.339.1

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
COPY rootfs/ /

# The apt timers would lock apt while a job installs packages. Without the
# .updated files, systemd rebuilds its caches at every boot.
RUN systemctl enable docker.socket docker.service zerun-runner.service \
    && systemctl mask apt-daily.timer apt-daily-upgrade.timer e2scrub_reap.service \
    && install -d -o runner -g runner /opt/hostedtoolcache \
    && : > /etc/machine-id \
    && touch /etc/.updated /var/.updated
