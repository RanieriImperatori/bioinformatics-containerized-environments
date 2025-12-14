# fastqc CLI-only container

FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    fastqc perl ca-certificates \
    && rm -rf /var/lib/apt/lists/* /usr/share/doc/* /usr/share/man/* /usr/share/locale/*

RUN useradd -m -u 1000 bio && mkdir -p /data && chown -R bio:bio /data

USER bio
WORKDIR /data

ENTRYPOINT ["fastqc"]
