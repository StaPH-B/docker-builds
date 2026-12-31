FROM ubuntu:noble AS app

ARG MASH_VER="v2.3"
ARG SKETCH_VER="238"

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="Mash"
LABEL software.version="2.3"
LABEL description="Fast genome/metagenome distance estimation (MinHash), bundled with a refreshed RefSeq prokaryotic reference sketch (Zenodo 10.5281/zenodo.20293962)"
LABEL website="https://github.com/marbl/Mash"
LABEL license="https://github.com/marbl/Mash/blob/master/LICENSE.txt"
LABEL maintainer="Arnold Rodriguez"
LABEL maintainer.email="arnold.rodriguezhilario@flhealth.gov"

RUN apt-get update && apt-get install --no-install-recommends -y \
    wget \
    curl \
    ca-certificates \
    procps \
    jq \
    unzip && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

# install mash 2.3 precompiled linux64 binary
RUN wget https://github.com/marbl/Mash/releases/download/${MASH_VER}/mash-Linux64-${MASH_VER}.tar && \
    tar -xvf mash-Linux64-${MASH_VER}.tar --no-same-owner && \
    rm mash-Linux64-${MASH_VER}.tar && \
    mv /mash-Linux64-${MASH_VER}/mash /usr/local/bin/ && \
    mkdir /data

# refreshed RefSeq prokaryotic sketch, embedded at build time
# Download the requested RefSeq prokaryotic sketch from Zenodo
RUN set -eux && \
    mkdir -p /db && \
    curl -fsSL \
        -A "MashRefSeqDocker/1.0" \
        https://zenodo.org/api/records/13901152 \
        -o /tmp/zenodo.json && \
    DOWNLOAD_URL="$(jq -er \
        --arg filename "RefSeqSketches_${SKETCH_VER}.msh.gz" \
        '.files[] | select(.key == $filename) | .links.self' \
        /tmp/zenodo.json)" && \
    curl -fSL \
        -A "MashRefSeqDocker/1.0" \
        "$DOWNLOAD_URL" \
        -o /db/RefSeqProkSketchesv${SKETCH_VER}.msh.gz && \
    gunzip /db/RefSeqProkSketchesv${SKETCH_VER}.msh.gz && \
    ln -s /db/RefSeqProkSketchesv${SKETCH_VER}.msh \
          /db/RefSeqProkSketches.msh && \
    rm /tmp/zenodo.json

ENV LC_ALL=C

CMD ["/bin/bash", "-c", "mash -h && echo '** RefSeq prokaryotic reference sketch (v${SKETCH_VER}) is located at /db/RefSeqProkSketchesv${SKETCH_VER}.msh'"]

WORKDIR /data

FROM app AS test

ARG SKETCH_VER

# verify tool and reference sketch integrity
WORKDIR /db
RUN mash --version && mash -h && \
    mash info RefSeqProkSketchesv${SKETCH_VER}.msh | head -n 10 && \
    mash info /db/RefSeqProkSketches.msh | head -n 10

# functional test: Enterobacter hormaechei FDAARGOS_1433 (ECC) screened against the refreshed sketch
WORKDIR /test
RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/019/048/245/GCF_019048245.1_ASM1904824v1/GCF_019048245.1_ASM1904824v1_genomic.fna.gz && \
    gunzip GCF_019048245.1_ASM1904824v1_genomic.fna.gz && \
    mash screen -p 4 /db/RefSeqProkSketchesv${SKETCH_VER}.msh GCF_019048245.1_ASM1904824v1_genomic.fna | sort -gr | head

# testing generic named sketch created by link
RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/069/185/GCF_000069185.1_ASM6918v1/GCF_000069185.1_ASM6918v1_genomic.fna.gz && \
    gunzip GCF_000069185.1_ASM6918v1_genomic.fna.gz && \
    mash screen -p 4 /db/RefSeqProkSketches.msh GCF_019048245.1_ASM1904824v1_genomic.fna | sort -gr | head
 