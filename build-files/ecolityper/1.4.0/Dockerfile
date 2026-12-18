FROM ubuntu:noble AS app

ARG ECOLITYPER_VER="1.4.0"
ARG DIAMOND_VER="2.1.10"
ARG ABRICATE_VER="1.4.0"
ARG ANY2FASTA_VER="0.8.1"
ARG MLST_VER="2.35.0"

# 'LABEL' instructions tag the image with metadata that might be important to the user
LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="EcoliTyper"
LABEL software.version="${ECOLITYPER_VER}"
LABEL description="A species-optimized computational pipeline for comprehensive genotyping and surveillance of Escherichia coli"
LABEL website="https://github.com/bbeckley-hub/EcoliTyper"
LABEL license="https://github.com/bbeckley-hub/EcoliTyper/blob/main/LICENSE"
LABEL maintainer="Erin Young"
LABEL maintainer.email="eriny@utah.gov"

# 'RUN' executes code during the build
# Install dependencies via apt-get or yum if using a centos or fedora base
RUN apt-get update && apt-get install -y --no-install-recommends \
  python3 \
  python3-pip \
  perl \
  prodigal \
  libbio-perl-perl \
  libmoo-perl \
  liblist-moreutils-perl \
  libjson-perl \
  liblwp-protocol-https-perl \
  libwww-perl \
  libpath-tiny-perl \
  libfile-which-perl \
  ncbi-blast+ \
  prodigal \
  fastani \
  hmmer \
  mummer \
  wget \
  curl \
  ca-certificates \
  gzip \
  unzip && \
  apt-get autoclean && rm -rf /var/lib/apt/lists/*

# get any2fasta
RUN wget --progress=dot:giga https://github.com/tseemann/any2fasta/archive/refs/tags/v${ANY2FASTA_VER}.tar.gz && \
  tar -xvf v${ANY2FASTA_VER}.tar.gz && \
  rm v${ANY2FASTA_VER}.tar.gz && \
  chmod +x /any2fasta-${ANY2FASTA_VER}/any2fasta

# download abricate
RUN wget --progress=dot:giga https://github.com/tseemann/abricate/archive/v${ABRICATE_VER}.tar.gz && \
  tar -zxvf v${ABRICATE_VER}.tar.gz && \
  rm -rf v${ABRICATE_VER}.tar.gz 

# get mlst
RUN wget --progress=dot:giga https://github.com/tseemann/mlst/archive/v${MLST_VER}.tar.gz && \
  tar -xzf v${MLST_VER}.tar.gz && \
  rm v${MLST_VER}.tar.gz

# download diamond
RUN wget --progress=dot:giga https://github.com/bbuchfink/diamond/releases/download/v${DIAMOND_VER}/diamond-linux64.tar.gz &&\
  tar -C /usr/local/bin -xvf diamond-linux64.tar.gz && \
  rm diamond-linux64.tar.gz

# download ecolityper
RUN wget --progress=dot:giga https://github.com/bbeckley-hub/EcoliTyper/archive/refs/tags/v${ECOLITYPER_VER}.tar.gz && \
  pip install --no-cache-dir --break-system-packages v${ECOLITYPER_VER}.tar.gz && \
  rm v${ECOLITYPER_VER}.tar.gz

# set $PATH
# set perl locale settings for singularity compatibility
ENV PATH="/abricate-${ABRICATE_VER}/bin:/any2fasta-${ANY2FASTA_VER}:/mlst-${MLST_VER}/bin:$PATH"\
  LC_ALL=C

RUN abricate --setupdb && \
    ecolityper --update-amr-db && \
    ecolityper --pull-mlst-db && \
    ecolityper --pull-mge-db

CMD ["ecolityper", "-h"]

# 'WORKDIR' sets working directory
WORKDIR /data

##### ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- #####
##### Step 2. Set up the testing stage.                                 #####
##### The docker image is built to the 'test' stage before merging, but #####
##### the test stage (or any stage after 'app') will be lost.           #####
##### ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- #####

# A second FROM insruction creates a new stage
FROM app AS test

# set working directory so that all test inputs & outputs are kept in /test
WORKDIR /test

# print help and version info; check dependencies (not all software has these options available)
# Mostly this ensures the tool of choice is in path and is executable
RUN ecolityper -h && ecolityper -v

RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz && \
  gunzip GCF_000005845.2_ASM584v2_genomic.fna.gz && \
  ecolityper -i GCF_000005845.2_ASM584v2_genomic.fna -o results/ && \
  ls results/* && echo "-----" && ls results && echo "-----" && \
  head results/EcoliTyper_final_report/ecolityper_comprehensive_report.tsv

RUN pip list