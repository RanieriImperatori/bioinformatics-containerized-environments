FROM debian:bookworm-slim

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Install minimal runtime dependencies
# - Java (required)
# - curl (to download Nextflow)
# - ca-certificates (TLS)
RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-17-jre-headless \
    curl \
    ca-certificates \
    procps \
    && rm -rf /var/lib/apt/lists/* /usr/share/doc/* /usr/share/man/* /usr/share/locale/*

# Create non-root user
RUN useradd -m -u 1000 nf && \
    mkdir -p /data /work && \
    chown -R nf:nf /data /work

USER nf
WORKDIR /work

# Install Nextflow
ENV NXF_HOME=/home/nf/.nextflow
ENV PATH=/home/nf/.nextflow/bin:$PATH

RUN curl -fsSL https://get.nextflow.io | bash && \
    mkdir -p /home/nf/.nextflow/bin && \
    mv nextflow /home/nf/.nextflow/bin/nextflow

WORKDIR /work

ENTRYPOINT ["nextflow"]
