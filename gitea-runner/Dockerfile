# https://developers.home-assistant.io/docs/add-ons/configuration#add-on-dockerfile
ARG BUILD_FROM=ghcr.io/home-assistant/base:latest
FROM ${BUILD_FROM}

# Execute during the build of the image
ARG TEMPIO_VERSION=2026.07.0
ARG GITEA_RUNNER_VERSION=6.2.0
ARG TARGETARCH

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN \
    if [ -z "${TARGETARCH}" ]; then \
        echo "TARGETARCH is not set, please use Docker BuildKit for the build." && exit 1; \
    fi \
    && case "${TARGETARCH}" in \
        amd64) tempio_arch="amd64" ;; \
        arm64) tempio_arch="aarch64" ;; \
        *) echo "Unsupported TARGETARCH: ${TARGETARCH}" && exit 1 ;; \
    esac \
    && curl -sSLf -o /usr/bin/tempio \
        "https://github.com/home-assistant/tempio/releases/download/${TEMPIO_VERSION}/tempio_${tempio_arch}" \
    && chmod a+x /usr/bin/tempio

# Invalidate the apk layer cache on every version bump so Alpine updates are never skipped
ARG BUILD_VERSION
RUN : "${BUILD_VERSION:-}" && apk --no-cache add \
    bash \
    ca-certificates \
    curl \
    docker \
    fuse-overlayfs \
    git \
    nftables \
    nodejs \
    openssh-client \
    pigz \
    tzdata

# Download and verify official Gitea Runner release binary
RUN \
    case "${TARGETARCH}" in \
        amd64) runner_arch="amd64" ;; \
        arm64) runner_arch="arm64" ;; \
        *) echo "Unsupported TARGETARCH: ${TARGETARCH}" && exit 1 ;; \
    esac \
    && runner_bin="gitea-runner-${GITEA_RUNNER_VERSION}-linux-${runner_arch}" \
    && curl -sSLf -o "/tmp/${runner_bin}" \
        "https://gitea.com/gitea/runner/releases/download/v${GITEA_RUNNER_VERSION}/${runner_bin}" \
    && curl -sSLf -o /tmp/checksums.txt \
        "https://gitea.com/gitea/runner/releases/download/v${GITEA_RUNNER_VERSION}/checksums.txt" \
    && (cd /tmp && grep "  ${runner_bin}$" checksums.txt | sha256sum -c -) \
    && mv "/tmp/${runner_bin}" /usr/local/bin/gitea-runner \
    && chmod a+x /usr/local/bin/gitea-runner \
    && rm -f /tmp/checksums.txt

ENV HOME=/data
ENV GITEA_RUNNER_DATA=/data

# Copy root filesystem
COPY rootfs /

# Set permissions for s6 services and scripts
RUN chmod +x \
    /etc/s6-overlay/s6-rc.d/init-gitea-runner/run \
    /etc/s6-overlay/s6-rc.d/init-gitea-runner/up \
    /etc/s6-overlay/s6-rc.d/dockerd/run \
    /etc/s6-overlay/s6-rc.d/dockerd/finish \
    /etc/s6-overlay/s6-rc.d/gitea-runner/run \
    /etc/s6-overlay/s6-rc.d/gitea-runner/finish

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY

LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Jean-Michel Picod <jmichel.p@gmail.com>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Apps" \
    org.opencontainers.image.authors="Jean-Michel Picod <jmichel.p@gmail.com>" \
    org.opencontainers.image.licenses="Apache 2.0" \
    org.opencontainers.image.url="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
