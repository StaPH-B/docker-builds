ARG FLYE_VER="2.9.7"

FROM ubuntu:jammy AS builder

ARG FLYE_VER

RUN apt-get update && apt-get install --no-install-recommends -y \
    make \
    gcc \
    g++ \
    python3 \
    python3-pip \
    python3-setuptools \
    zlib1g-dev \
    wget \
    ca-certificates \
    procps && \
    rm -rf /var/lib/apt/lists/* && apt-get autoclean

RUN wget --progress=dot:giga https://github.com/fenderglass/Flye/archive/${FLYE_VER}.tar.gz && \
    tar -xf ${FLYE_VER}.tar.gz && \
    cd Flye-${FLYE_VER} && \
    python3 setup.py install

FROM ubuntu:jammy AS app

ARG FLYE_VER

LABEL base.image="ubuntu:jammy"
LABEL dockerfile.version="1"
LABEL software="Flye"
LABEL software.version="${FLYE_VER}"
LABEL description="Fast and accurate de novo assembler for single molecule sequencing reads"
LABEL website="https://github.com/fenderglass/Flye"
LABEL license="https://github.com/fenderglass/Flye/blob/flye/LICENSE"
LABEL maintainer="Erin Young"
LABEL maintainer.email="eriny@utah.gov"
LABEL maintainer2="Curtis Kapsak"
LABEL maintainer2.email="kapsakcj@gmail.com"

# Minimal requirements to run Flye in final image
# python3-distutils is required for test_toy.py , but might not be needed at runtime
RUN apt-get update && apt-get install --no-install-recommends -y \
    python3 \
    python3-distutils \
    procps && \
    rm -rf /var/lib/apt/lists/* && apt-get autoclean

COPY --from=builder /usr/local/lib/python3.10/dist-packages /usr/local/lib/python3.10/dist-packages
COPY --from=builder /usr/local/bin /usr/local/bin

WORKDIR /data
CMD ["flye", "--help"]

# For Singularity compatibility
ENV LC_ALL=C

FROM app AS test

# Run Flye version and help for quick validation
RUN flye --version && flye --help

# Copy Flye source files from builder for running tests
COPY --from=builder /Flye-${FLYE_VER} /Flye-${FLYE_VER}

# Run Flye's built-in toy dataset test
RUN python3 /Flye-${FLYE_VER}/flye/tests/test_toy.py

WORKDIR /test

# Download test data and perform an assembly
RUN apt-get update && apt-get install --no-install-recommends -y wget ca-certificates && \
    wget --progress=dot:giga https://zenodo.org/records/10779911/files/df_test_files.tar.gz?download=1 -O dataset.tar.gz && \
    tar -xvf dataset.tar.gz && \
    flye --nano-raw test_files/test_nanopore.fastq.gz -o flye-test-salm-plasmid --threads 1
