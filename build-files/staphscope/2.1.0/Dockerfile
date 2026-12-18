FROM ubuntu:noble AS app

ARG STAPHSCOPE_VER="2.1.0"
ARG DIAMOND_VER="2.1.10"
ARG ABRICATE_VER="1.4.0"
ARG ANY2FASTA_VER="0.8.1"
ARG MLST_VER="2.35.0"
ARG SNIPPY_VER="4.6.0"
ARG AGRVATE_VER="1.0.2"
ARG SEQKIT_VER="2.14.0"

# 'LABEL' instructions tag the image with metadata that might be important to the user
LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="StaphScope"
LABEL software.version="${STAPHSCOPE_VER}"
LABEL description="Staphylococcus aureus genomic typing and analysis"
LABEL website="https://github.com/bbeckley-hub/staphscope-typing-tool"
LABEL license="https://github.com/bbeckley-hub/staphscope-typing-tool/blob/main/LICENSE"
LABEL maintainer="Erin Young"
LABEL maintainer.email="eriny@utah.gov"

# 'RUN' executes code during the build
# Install dependencies via apt-get or yum if using a centos or fedora base
# StaphScope's bundled setup scripts (database_amr.sh and mlst_database.sh) invoke git clone
RUN apt-get update && apt-get install -y --no-install-recommends \
  python3 \
  python3-pip \
  perl \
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
  seqkit \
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

# Adding snippy
RUN wget --progress=dot:giga https://github.com/tseemann/snippy/archive/v${SNIPPY_VER}.tar.gz && \
  tar -zxf v${SNIPPY_VER}.tar.gz && \
  rm v${SNIPPY_VER}.tar.gz

# Adding agrvate
RUN wget --progress=dot:giga https://github.com/VishnuRaghuram94/AgrVATE/archive/refs/tags/v${AGRVATE_VER}.tar.gz && \
  tar -xvf v${AGRVATE_VER}.tar.gz && \
  rm v${AGRVATE_VER}.tar.gz && \
  chmod +x /AgrVATE-${AGRVATE_VER}/agrvate

# download SEQKIT
RUN wget --progress=dot:giga https://github.com/shenwei356/seqkit/releases/download/v${SEQKIT_VER}/seqkit_linux_amd64.tar.gz && \
	tar -xzf seqkit_linux_amd64.tar.gz && \
	mv seqkit /usr/local/bin/. && \
	rm seqkit_linux_amd64.tar.gz

# download diamond
RUN wget --progress=dot:giga https://github.com/bbuchfink/diamond/releases/download/v${DIAMOND_VER}/diamond-linux64.tar.gz &&\
  tar -C /usr/local/bin -xvf diamond-linux64.tar.gz && \
  rm diamond-linux64.tar.gz

# download staphscope
RUN wget --progress=dot:giga https://github.com/bbeckley-hub/staphscope-typing-tool/archive/refs/tags/v${STAPHSCOPE_VER}.tar.gz && \
  pip install --no-cache-dir --break-system-packages v${STAPHSCOPE_VER}.tar.gz scipy plotly && \
  rm v${STAPHSCOPE_VER}.tar.gz 

# Adding staphscope-mge-data
RUN mkdir -p /usr/share/staphscope/modules && \
  wget --progress=dot:giga https://github.com/bbeckley-hub/staphscope-typing-tool/releases/download/v${STAPHSCOPE_VER}/staphscope-mge-data-v${STAPHSCOPE_VER}.zip && \
  unzip staphscope-mge-data-v${STAPHSCOPE_VER}.zip && \
  mv staphscope-mge-data-v${STAPHSCOPE_VER}/mge_module /usr/share/staphscope/modules/. && \
  rm -rf staphscope-mge-data-v${STAPHSCOPE_VER} && \
  # check that the python script has the right path
  ls /usr/share/staphscope/modules/mge_module/MGEFinder.py \
    /usr/share/staphscope/modules/mge_module/mobileOG-db/beatrix-1-6_v1_all/mobileOG-db-beatrix-1.6.dmnd

# Adding staphscope-sccmec-data
RUN mkdir -p /usr/share/staphscope/modules && \
  wget --progress=dot:giga https://github.com/bbeckley-hub/staphscope-typing-tool/releases/download/v${STAPHSCOPE_VER}/staphscope-sccmec-data-v${STAPHSCOPE_VER}.zip && \
  unzip staphscope-sccmec-data-v${STAPHSCOPE_VER}.zip && \
  mv staphscope-sccmec-data-v${STAPHSCOPE_VER}/sccmec_module_cge /usr/share/staphscope/modules/. && \
  rm -rf staphscope-sccmec-data-v${STAPHSCOPE_VER} && \
  # verify that everything is in the right path
  ls /usr/share/staphscope/modules/sccmec_module_cge \
    /usr/share/staphscope/modules/sccmec_module_cge/database \
    /usr/share/staphscope/modules/sccmec_module_cge/script_dir

# set $PATH
# set perl locale settings for singularity compatibility
ENV PATH="/abricate-${ABRICATE_VER}/bin:\
/any2fasta-${ANY2FASTA_VER}:\
/mlst-${MLST_VER}/bin:\
/snippy-${SNIPPY_VER}/bin:\
/snippy-${SNIPPY_VER}/binaries/linux:\
/snippy-${SNIPPY_VER}/binaries/noarch:\
/AgrVATE-${AGRVATE_VER}:\
$PATH"\
  LC_ALL=C

# ABRicate databases
RUN abricate --setupdb

# AMR database
RUN staphscope --update-amr-db

# MLST database
RUN staphscope --pull-mlst-db

CMD ["staphscope", "-h"]

# 'WORKDIR' sets working directory
WORKDIR /data

##### ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- #####
##### Step 2. Set up the testing stage.                                 #####
##### The docker image is built to the 'test' stage before merging, but #####
##### the test stage (or any stage after 'app') will be lost.           #####
##### ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- ----- #####

# A second FROM insruction creates a new stage
FROM app AS test

ARG STAPHSCOPE_VER

# set working directory so that all test inputs & outputs are kept in /test
WORKDIR /test

# print help and version info; check dependencies (not all software has these options available)
# Mostly this ensures the tool of choice is in path and is executable
RUN staphscope -h && \
    staphscope -v

RUN wget --progress=dot:giga https://github.com/bbeckley-hub/staphscope-typing-tool/archive/refs/tags/v${STAPHSCOPE_VER}.tar.gz && \
  tar -xvf v${STAPHSCOPE_VER}.tar.gz && \
  staphscope -i staphscope-typing-tool-${STAPHSCOPE_VER}/tests/test.fna -o results/ && \
  head results/Staphscope_final_report/staphscope_comprehensive_report.tsv

WORKDIR /test2

RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/013/425/GCF_000013425.1_ASM1342v1/GCF_000013425.1_ASM1342v1_genomic.fna.gz && \
  gunzip GCF_000013425.1_ASM1342v1_genomic.fna.gz && \
  staphscope -i GCF_000013425.1_ASM1342v1_genomic.fna -o results/ && \
  head results/Staphscope_final_report/staphscope_comprehensive_report.tsv

RUN pip list