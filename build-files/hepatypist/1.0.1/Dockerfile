ARG HEPATYPIST_VER="1.0.1"

FROM ubuntu:noble AS app

ARG HEPATYPIST_VER

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="Hepatypist"
LABEL software.version="${HEPATYPIST_VER}"
LABEL description="Python package for subgenotyping and phylogenetic placement of Hepatitis A Virus."
LABEL website="https://github.com/MASPHL-Bioinformatics/Hepatypist"
LABEL license="https://github.com/MASPHL-Bioinformatics/Hepatypist/blob/main/LICENSE"
LABEL maintainer="Erin Young"
LABEL maintainer.email="eriny@utah.gov"

WORKDIR /opt

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    ca-certificates \
    libgomp1 \
    python3-datrie \
    python3-pip \
    python3-six \
    mafft \
    fasttree \
    ncbi-blast+ && \
    apt-get autoclean && rm -rf /var/lib/apt/lists/*

# Install Hepatypist from GitHub release tag
RUN wget --progress=dot:giga "https://github.com/MASPHL-Bioinformatics/Hepatypist/archive/refs/tags/v${HEPATYPIST_VER}.tar.gz" && \
    pip install --no-cache-dir --break-system-packages "v${HEPATYPIST_VER}.tar.gz" \
    snakemake==7.32.4 \
    pulp==2.7.0 \
    pandas==2.2.3 \
    matplotlib==3.10.1 \
    seaborn==0.13.2 \
    baltic==0.3.0 \
    biopython==1.85 \
    ete3==3.1.2 \
    loguru==0.7.2 \
    pyyaml && \
    rm -f "v${HEPATYPIST_VER}.tar.gz"

ENV LC_ALL=C

WORKDIR /data

CMD [ "hepatypist", "--help" ]


FROM app AS test

ARG HEPATYPIST_VER

WORKDIR /test

RUN hepatypist --help && \
    blastn -version && \
    mafft --version && \
    FastTree -expert > /dev/null || fasttree -expert > /dev/null

RUN wget --progress=dot:giga "https://github.com/MASPHL-Bioinformatics/Hepatypist/archive/refs/tags/v${HEPATYPIST_VER}.tar.gz" && \
    tar -xvf v${HEPATYPIST_VER}.tar.gz

RUN hepatypist -q Hepatypist-${HEPATYPIST_VER}/tests/success_test.fasta -o Hepatypist-${HEPATYPIST_VER}/out_success -n 4 || { cat Hepatypist-${HEPATYPIST_VER}/out_success/log-*.log; exit 1; } && \
    python3 Hepatypist-${HEPATYPIST_VER}/tests/integration.py \
      --expected Hepatypist-${HEPATYPIST_VER}/tests/success/results.tsv \
      --testdir Hepatypist-${HEPATYPIST_VER}/out_success && \
    hepatypist -q Hepatypist-${HEPATYPIST_VER}/tests/failure_test.fasta -o Hepatypist-${HEPATYPIST_VER}/out_failure -n 4 || { cat Hepatypist-${HEPATYPIST_VER}/out_failure/log-*.log; exit 1; } && \
    python3 Hepatypist-${HEPATYPIST_VER}/tests/integration.py \
      --expected Hepatypist-${HEPATYPIST_VER}/tests/failure/results.tsv \
      --testdir Hepatypist-${HEPATYPIST_VER}/out_failure

RUN pip list