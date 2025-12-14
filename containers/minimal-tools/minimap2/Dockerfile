FROM debian:bookworm-slim

# Dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    minimap2 ca-certificates zlib1g libbz2-1.0 \
    && rm -rf /var/lib/apt/lists/* /usr/share/doc/* /usr/share/man/* /usr/share/locale/*

# Non-root user
RUN useradd -m -u 1000 bio && mkdir -p /data && chown -R bio:bio /data

USER bio
WORKDIR /data

ENTRYPOINT [ "minimap2" ]