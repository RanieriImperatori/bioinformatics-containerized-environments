FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends wget ca-certificates && \
    wget -O /usr/local/bin/fastp https://github.com/OpenGene/fastp/releases/latest/download/fastp && \
    chmod +x /usr/local/bin/fastp && \
    rm -rf /var/lib/apt/lists/* /usr/share/man/* /usr/share/doc/* /usr/share/locale/*

RUN useradd -m -u 1000 bio && mkdir -p /data && chown -R bio:bio /data

USER bio
WORKDIR /data

ENTRYPOINT ["fastp"]
