# Deliberately unpinned: GitHub stops accepting runners some time after a new release,
# so the scheduled build in CI keeps this image on the current runner version.
FROM ghcr.io/actions/actions-runner:latest

USER root

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gnupg \
        build-essential \
        zip \
        rsync \
        jq \
        git \
        gettext-base \
        wget \
        python3 \
        python3-pip \
        python3-venv \
        python-is-python3 \
        golang-go \
        bsdextrautils \
    && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y nodejs \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*


ARG TARGETARCH

# dasel stays on v2: workflows call it with the v2 syntax (`dasel -f <file> put ...`), which v3 removed.
ARG YQ_VERSION=4.55.1
ARG DASEL_VERSION=2.8.1

RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64|arm64) ;; \
        *) echo "Unsupported arch: ${TARGETARCH}" && exit 1 ;; \
    esac; \
    \
    curl -fsSL -o /usr/local/bin/yq \
        "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/yq_linux_${TARGETARCH}" \
    && chmod +x /usr/local/bin/yq; \
    \
    curl -fsSL -o /usr/local/bin/dasel \
        "https://github.com/TomWright/dasel/releases/download/v${DASEL_VERSION}/dasel_linux_${TARGETARCH}" \
    && chmod +x /usr/local/bin/dasel


ARG SOPS_VERSION=3.12.2
ARG AGE_VERSION=1.3.1
ARG COSIGN_VERSION=3.0.6
ARG CRANE_VERSION=0.21.5

RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) LINUX_ARCH="amd64"; GOCRANE_ARCH="x86_64" ;; \
        arm64) LINUX_ARCH="arm64"; GOCRANE_ARCH="arm64" ;; \
    esac; \
    \
    curl -fsSL -o /usr/local/bin/sops \
        "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.${LINUX_ARCH}" \
    && chmod +x /usr/local/bin/sops; \
    \
    curl -fsSL "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-${LINUX_ARCH}.tar.gz" \
        | tar -xz -C /usr/local/bin --strip-components=1 age/age age/age-keygen; \
    \
    curl -fsSL -o /usr/local/bin/cosign \
        "https://github.com/sigstore/cosign/releases/download/v${COSIGN_VERSION}/cosign-linux-${LINUX_ARCH}" \
    && chmod +x /usr/local/bin/cosign; \
    \
    curl -fsSL \
        "https://github.com/google/go-containerregistry/releases/download/v${CRANE_VERSION}/go-containerregistry_Linux_${GOCRANE_ARCH}.tar.gz" \
        | tar -xz -C /usr/local/bin crane \
    && chmod +x /usr/local/bin/crane

RUN export PROTON_PASS_CLI_INSTALL_DIR=/usr/local/bin && \
    curl -fsSL https://proton.me/download/pass-cli/install.sh | bash

USER runner
