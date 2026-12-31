FROM ubuntu:noble AS app

# for easy upgrade later. ARG variables only persist during image build time
ARG MINIMAP2_VER="2.31"
ARG MASH_VER="2.3"
ARG KAPTIVE_VER="3.4.0"
# ARG VP_GENOMOSEROTYPING_VER="1.1"

LABEL base.image="ubuntu:noble"
LABEL dockerfile.version="1"
LABEL software="Kaptive"
LABEL software.version="${KAPTIVE_VER}"
LABEL description="Report information about surface polysaccharide loci for Klebsiella pneumoniae species complex and Acinetobacter baumannii genome assemblies"
LABEL website="https://github.com/klebgenomics/Kaptive/"
LABEL license="https://github.com/klebgenomics/Kaptive/blob/master/LICENSE"
LABEL website.VPdatabase="https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping"
LABEL license.VPdatabase="https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping/blob/main/LICENSE"
LABEL maintainer="Tamas Stirling"
LABEL maintainer.email="stirling.tamas@gmail.com"
LABEL maintainer2="Curtis Kapsak"
LABEL maintainer2.email="kapsakcj@gmail.com"
LABEL maintainer3="Erin Young"
LABEL maintainer3.email="eriny@utah.gov"

# install prerequisites. Cleanup apt garbage
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-pip \
    wget \
    ca-certificates \
    bzip2 \
    procps \
    curl && \
    rm -rf /var/lib/apt/lists/* && apt-get autoclean

# mash; update UID and GID of mash files; make /data
# UID and GID changes because the original owner is UID: 1081147385 and GID: 1360859114 which does NOT play well with systems that limits GIDs and UIDs
RUN wget --progress=dot:giga https://github.com/marbl/Mash/releases/download/v${MASH_VER}/mash-Linux64-v${MASH_VER}.tar && \
    tar -xvf mash-Linux64-v${MASH_VER}.tar --no-same-owner && \
    rm -rf mash-Linux64-v${MASH_VER}.tar && \
    chown root:root /mash-Linux64-v${MASH_VER}/* 

# install minimap2 binary; make /data
RUN curl -L https://github.com/lh3/minimap2/releases/download/v${MINIMAP2_VER}/minimap2-${MINIMAP2_VER}_x64-linux.tar.bz2 | \
    tar -jxvf - --no-same-owner

# install kaptive
RUN pip install --no-cache-dir --break-system-packages kaptive==${KAPTIVE_VER}

# download databases
RUN \
    # list available databases
    kaptive db available && \
    # download all available database && \
    kaptive database install all && \
    # list downloaded databases
    kaptive db ls

# download Vibrio databases
# Kaptive has updated how they add databases
# https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping contains some Vibro schemes, but not the required metadata files
# https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping/pull/6 can be used to add these Vibrio schemes
# NOTE: these commands below rely upon the presence of the add-db-metadata branch in the tombdstanton/vibrio_parahaemolyticus_genomoserotyping repo; if this branch is not available, the commands will fail. May need to change the strategy in the future
RUN kaptive db add VibrioPara_Kaptivedb_K tomdstanton vibrio_parahaemolyticus_genomoserotyping -b add-db-metadata && \
    kaptive db add VibrioPara_Kaptivedb_O tomdstanton vibrio_parahaemolyticus_genomoserotyping -b add-db-metadata && \
    kaptive db ls

# set PATH
ENV PATH="/mash-Linux64-v${MASH_VER}:/minimap2-${MINIMAP2_VER}_x64-linux:${PATH}"

# set working directory
WORKDIR /data

# default command is to print help options
CMD [ "kaptive", "--help" ]

# test layer
FROM app AS test

RUN kaptive --help && kaptive --version

WORKDIR /test1

# test with A. baumannii; testing both k and o locus
RUN echo "downloading an A. baumannii genome & testing Kaptive..." && \
    wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/016/486/705/GCA_016486705.1_PDT000751301.1/GCA_016486705.1_PDT000751301.1_genomic.fna.gz && \
    gzip -d GCA_016486705.1_PDT000751301.1_genomic.fna.gz && \
    kaptive type ab_k GCA_016486705.1_PDT000751301.1_genomic.fna -o abau_k.txt && head abau_k.txt && \
    kaptive type ab_o GCA_016486705.1_PDT000751301.1_genomic.fna -o abau_o.txt && head abau_o.txt

WORKDIR /test2

# test with K. pneumoniae; testing both k and o locus
RUN echo "downloading an K. pneumoniae genome & testing Kaptive..." && \
    mkdir -p assemblies && \
    wget --progress=dot:giga -P assemblies/ https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/268/055/GCA_022268055.1_PDT000434809.1/GCA_022268055.1_PDT000434809.1_genomic.fna.gz && \
    gzip -d assemblies/*.fna.gz && \
    kaptive type kpsc_k assemblies/*.fna -o kpneu_k.txt && \
    kaptive type kpsc_o assemblies/*.fna -o kpneu_o.txt && \
    head kpneu_k.txt kpneu_o.txt

WORKDIR /test3
# test with E. coli
RUN wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/018/509/925/GCA_018509925.1_PDT001047072.1/GCA_018509925.1_PDT001047072.1_genomic.fna.gz && \
    gunzip GCA_018509925.1_PDT001047072.1_genomic.fna.gz && \
    kaptive type ecoli_kps GCA_018509925.1_PDT001047072.1_genomic.fna -o ecoli.txt && \
    head ecoli.txt

WORKDIR /test4
### test with at 2 Vibrio parahaemolyticus genomes with a known serotype. These 2 are pulled from the publication describing custom database ##
# GCA_001558495.2 - expect OL1 and KL1
# GCA_001728135.1 - expect OL4 KL53
# more info on test genome here: https://www.ncbi.nlm.nih.gov/data-hub/genome/GCF_001558495.2/
# strain: ATCC17802
# more info on 2nd test genome here: https://www.ncbi.nlm.nih.gov/data-hub/genome/GCF_001728135.1/
# strain: CDC_K5009W
RUN echo "downloading an 2 V. parahaemolyticus genomes & testing Kaptive..." && \
    wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/558/495/GCF_001558495.2_ASM155849v2/GCF_001558495.2_ASM155849v2_genomic.fna.gz && \
    wget --progress=dot:giga https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/728/135/GCF_001728135.1_ASM172813v1/GCF_001728135.1_ASM172813v1_genomic.fna.gz && \
    gzip -d GCF_001558495.2_ASM155849v2_genomic.fna.gz && \
    gzip -d GCF_001728135.1_ASM172813v1_genomic.fna.gz && \
    kaptive type vpar_k *.fna -o Vparahaemolyticus_K.txt && \
    kaptive type vpar_o *.fna -o Vparahaemolyticus_O.txt && \
    head Vparahaemolyticus_K.txt Vparahaemolyticus_O.txt

RUN echo "listing downloaded databases..." && kaptive db ls

RUN pip list   
