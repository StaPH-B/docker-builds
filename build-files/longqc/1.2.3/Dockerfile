ARG LONGQC_VER="1.2.3"

FROM ubuntu:noble AS builder
ARG LONGQC_VER

WORKDIR /opt

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    ca-certificates \
    zlib1g-dev \
    libbz2-dev \
    liblzma-dev \
    build-essential && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

RUN wget --progress=dot:giga "https://github.com/yfukasawa/LongQC/archive/refs/tags/v${LONGQC_VER}.tar.gz" && \
    tar -xzf "v${LONGQC_VER}.tar.gz" && \
    rm "v${LONGQC_VER}.tar.gz" && \
    mv "LongQC-${LONGQC_VER}" /opt/LongQC && \
    make -C /opt/LongQC/minimap2-coverage && \
    # sed is added so that longQC.py is executable on its own
    sed -i '1s;^;#!/usr/bin/env python3\n;' /opt/LongQC/longQC.py && \
    chmod +x /opt/LongQC/longQC.py

FROM ubuntu:noble AS app
ARG LONGQC_VER

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="LongQC"
LABEL software.version="${LONGQC_VER}"
LABEL description="A tool for the data quality control of the PacBio and ONT long reads, and it has two functionalities: sample QC and platform QC."
LABEL website="https://github.com/yfukasawa/LongQC"
LABEL license="https://github.com/yfukasawa/LongQC/blob/master/LICENSE"
LABEL maintainer="Raheel Ahmed"
LABEL maintainer.email="raheelsyedahmed@gmail.com"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    ca-certificates \
    procps \
    python3-pip && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*
     
RUN pip install --no-cache-dir --break-system-packages \
    numpy \
    scipy \
    "matplotlib>=2.1.2" \
    scikit-learn \
    "pandas>=0.24.0" \
    jinja2 \
    h5py \
    pysam \
    edlib

COPY --from=builder /opt/LongQC /usr/local/bin

ENV LC_ALL=C

WORKDIR /data

CMD ["longQC.py", "--help"]

FROM app AS test

WORKDIR /test

RUN longQC.py --help && \
    longQC.py sampleqc -h

# ONT test dataset
RUN wget --progress=dot:giga https://github.com/bactopia/bactopia-tests/raw/646919e3f8174f6cc1a462a78109ba8fdbcd92d3/species/portiera/reads/nanopore/ERR3772599.fastq.gz && \
    longQC.py sampleqc -x ont-ligation -o longqc_ONT_out ERR3772599.fastq.gz && \
    ls -la longqc_ONT_out/

# PacBio test dataset
RUN wget --progress=dot:giga https://downloads.pacbcloud.com/public/dataset/2021-11-Microbial-96plex/demultiplexed-reads/m64004_210929_143746.bc2002.bam && \
    longQC.py sampleqc -x pb-sequel -o longqc_PB_out m64004_210929_143746.bc2002.bam && \
    ls -la longqc_PB_out/

RUN pip list
