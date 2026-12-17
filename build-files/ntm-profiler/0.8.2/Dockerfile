FROM mambaorg/micromamba:2.10.0-ubuntu24.04 AS app

ARG NTM_PROFILER_VER="0.8.2"
ARG PATH_PROFILER_VER="5.3.0"

# commits are found on https://github.com/pathogen-profiler/ntm-db/commits/main
# this was the latest commit as of 2026-12-07
ARG DB_COMMIT="9ea183c820dd5cdcd49e23ca2f14b9630dfb02fb"

LABEL base.image="2.10.0-ubuntu24.04"
LABEL dockerfile.version="1"
LABEL software="NTM-Profiler"
LABEL software.version="${NTM_PROFILER_VER}"
LABEL description="Predict species and drug resistance from non-tuberculous mycobacteria (NTM) WGS data"
LABEL website="https://github.com/jodyphelan/NTM-Profiler"
LABEL license="https://github.com/jodyphelan/NTM-Profiler/blob/main/LICENSE"
LABEL maintainer="Erin Young"
LABEL maintainer.email="erin@utah.gov"

USER root

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    git \
    wget && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

# Install ntm-profiler directly from Bioconda (resolving conda-forge and bioconda dependencies)
RUN micromamba install -y -n base -c conda-forge -c bioconda \
    ntm-profiler=${NTM_PROFILER_VER} pathogen-profiler=${PATH_PROFILER_VER} python=3.10 && \
    micromamba clean --all --yes -f 

RUN cat /opt/conda/lib/python3.10/site-packages/pathogenprofiler/cli.py && whatever

ENV PATH="/opt/conda/bin:$PATH" \
    LC_ALL=C

RUN ntm-profiler update_db --branch main --commit ${DB_COMMIT} && \
    ntm-profiler list_db

CMD ["ntm-profiler", "--help"]

WORKDIR /data

# Test stage: verify ntm-profiler package, core Python/Bioconda dependencies, and CLI subcommands
FROM app AS test

RUN ntm-profiler --version && \
    ntm-profiler --help

WORKDIR /test

#RUN wget --progress=dot:giga ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR459/ERR459870/ERR459870_1.fastq.gz && \
#    wget --progress=dot:giga ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR459/ERR459870/ERR459870_2.fastq.gz
#
#RUN ntm-profiler profile -1 ERR459870_1.fastq.gz -2 ERR459870_2.fastq.gz -p ERR459870 -d ntm_out --txt --csv && \
#    ls ntm_out/ERR459870.results.json && \
#    head -n 30 ntm_out/ERR459870.results.txt

RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/069/185/GCF_000069185.1_ASM6918v1/GCF_000069185.1_ASM6918v1_genomic.fna.gz && \
    gunzip GCF_000069185.1_ASM6918v1_genomic.fna.gz

RUN ntm-profiler profile -f GCF_000069185.1_ASM6918v1_genomic.fna -p test_fasta -d ntm_out_fasta --txt --csv && \
    ls ntm_out_fasta/test_fasta.results.json && \
    head ntm_out_fasta/test_fasta.results.txt

RUN ntm-profiler list_db

RUN micromamba list -n base
