FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    samtools ca-certificates zlib1g libbz2-1.0 liblzma5 libcurl4 perl \
    && rm -rf /var/lib/apt/lists/* /usr/share/man/* /usr/share/doc/* /usr/share/locale/*

RUN useradd -m -u 1000 bio && mkdir -p /data && chown -R bio:bio /data

USER bio
WORKDIR /data

ENTRYPOINT ["samtools"]
