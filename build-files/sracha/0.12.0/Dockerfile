FROM ubuntu:noble AS app

ARG SRACHA_VER="0.12.0"

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="Sracha"
LABEL software.version="${SRACHA_VER}"
LABEL description="Fast SRA downloader and FASTQ converter, written in pure Rust."
LABEL website="https://github.com/rnabioco/sracha-rs"
LABEL license="https://github.com/rnabioco/sracha-rs/blob/main/LICENSE"
LABEL maintainer="Kutluhan Incekara"
LABEL maintainer.email="kutluhan.incekara@ct.gov"

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    ca-certificates && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

RUN wget https://github.com/rnabioco/sracha-rs/releases/download/v${SRACHA_VER}/sracha-${SRACHA_VER}-x86_64-unknown-linux-musl-v2.tar.gz &&\
    tar -C /usr/local/bin -xvf sracha-${SRACHA_VER}-x86_64-unknown-linux-musl-v2.tar.gz &&\
    rm sracha-${SRACHA_VER}-x86_64-unknown-linux-musl-v2.tar.gz &&\
    chmod +x /usr/local/bin/sracha

ENV LC_ALL=C

CMD [ "sracha", "--help" ]

WORKDIR /data

FROM app AS test

RUN sracha info SRR41962175
    
RUN sracha get SRR41962175



