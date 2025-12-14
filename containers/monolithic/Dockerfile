# STAGE 1: builder
FROM debian:bookworm-slim AS builder

ARG USERNAME=linuxbrew
ARG USER_UID=1000
ARG USER_GID=1000

ENV DEBIAN_FRONTEND=noninteractive \
    HOME=/home/${USERNAME}

# Install Homebrew build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential curl file git ca-certificates perl \
      python3 python3-distutils pkg-config wget procps \
      libbz2-dev liblzma-dev libssl-dev zlib1g-dev \
      libncurses-dev libreadline-dev libcurl4-openssl-dev \
    && rm -rf /var/lib/apt/lists/*

# Create user
RUN groupadd -g ${USER_GID} ${USERNAME} || true && \
    useradd -m -u ${USER_UID} -g ${USER_GID} -s /bin/bash ${USERNAME} || true

USER ${USERNAME}
WORKDIR /home/${USERNAME}

ENV PATH=/home/${USERNAME}/.linuxbrew/bin:/home/${USERNAME}/.linuxbrew/sbin:${PATH}

RUN /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" && \
    eval "$(/home/${USERNAME}/.linuxbrew/bin/brew shellenv)" && \
    brew update

RUN eval "$(/home/${USERNAME}/.linuxbrew/bin/brew shellenv)" && \
    brew install samtools bcftools minimap2 bwa fastqc fastp vcftools && \
    brew cleanup -s

# Strip binaries to reduce image size
RUN find /home/${USERNAME}/.linuxbrew -type f -executable -exec strip --strip-unneeded {} \; 2>/dev/null || true


# STAGE 2: runtime
FROM debian:bookworm-slim AS runtime

ARG USERNAME=linuxbrew
ARG USER_UID=1000
ARG USER_GID=1000

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    HOME=/home/${USERNAME}

ENV PATH=/home/${USERNAME}/.linuxbrew/bin:/home/${USERNAME}/.linuxbrew/sbin:/usr/local/bin:/usr/bin:/bin

RUN set -eux; \
    apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates zlib1g libbz2-1.0 liblzma5 libncurses6 libcurl4 libssl3 wget procps perl \
    && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    if ! getent passwd ${USERNAME} >/dev/null; then \
      groupadd -g ${USER_GID} ${USERNAME} 2>/dev/null || true; \
      useradd -m -u ${USER_UID} -g ${USER_GID} -s /bin/bash ${USERNAME} 2>/dev/null || true; \
    fi; \
    if ! getent passwd ${USERNAME} >/dev/null; then \
      echo "${USERNAME}:x:${USER_UID}:${USER_GID}:${USERNAME} user:${HOME}:/bin/bash" >> /etc/passwd; \
      mkdir -p ${HOME}; chown -R ${USER_UID}:${USER_GID} ${HOME}; \
    fi

COPY --from=builder /home/${USERNAME}/.linuxbrew /home/${USERNAME}/.linuxbrew

RUN set -eux; \
    chown -R ${USER_UID}:${USER_GID} /home/${USERNAME}; \
    rm -rf /usr/share/man/* /usr/share/doc/* /usr/share/locale/*; \
    ldconfig || true

USER ${USERNAME}
WORKDIR /home/${USERNAME}

CMD ["bash"]
