# VADR container

Main tool : [VADR](https://github.com/NLM-DIR/vadr)

Additional tools:

- fasta v36.3.8h (the tool, not the file format)
- infernal v1.1.5
- minimap2 2.30-r1287
- ncbi-blast+ v2.17.0
- perl v5.34.0
- python3 3.12.3
- R2DT v2.3

Basic information on how to use this tool:

- executable: `v-annotate.pl`
- additional executable: `fasta-trim-terminal-ambigs.pl`
- help: `-h`
- version: `-v`

## Description

> VADR is a suite of tools for classifying and analyzing sequences homologous to a set of reference models of viral genomes or gene families. It has been mainly tested for analysis of Norovirus, Dengue, and SARS-CoV-2 virus sequences in preparation for submission to the GenBank database.

## Additional information

:warning: **This docker image DOES contain VADR models that are downloaded by default with VADR's installation script `vadr-install.sh`.** We originally intended for this to the the slim docker image, but a change in v1.7's installation script resulted in the models being included in the image. We have left the models in the image for now and have created a separate docker image `staphb/vadr:1.8-slim` which does not include the models. Please see the dockerfile & README here for the actual "slim" version of the vadr docker image: [`build-files/vadr/1.8-slim/`](../1.8-slim/).

These model files are included:

- Caliciviridae 1.7-2
- Coronaviridae (coronaviruses including sars-cov-2) 1.6.3-1
- Ebolavirus 1.7-3 (new in VADR 1.8)
- Flaviviridae 1.7-3 (includes Dengue and HCV)
- Influenza 1.7-2
- MPXV 1.7-2
- RSV 1.7-1
- SARS-CoV-2 1.6.3-1
- Zika 1.7.1-2

To print this list (library names, versions and download sizes) from inside the container: `bash /opt/vadr/vadr/vadr-install.sh --list-models`

The MPXV 1.7-2 library has a different recommended command than earlier MPXV libraries (it uses `--minimap2` and has no protein HMM files); see the example below and the library's `00README.txt` (`/opt/vadr/vadr-models-mpxv/00README.txt`).

The default location for VADR models (bash variable `$VADRMODELDIR`) is `/opt/vadr/vadr-models/`. Some model files are stored in their own subdirectories:
```bash
$ ls -d /opt/vadr/vadr-models*
/opt/vadr/vadr-models         /opt/vadr/vadr-models-corona  /opt/vadr/vadr-models-flavi  /opt/vadr/vadr-models-mpxv  /opt/vadr/vadr-models-sarscov2
/opt/vadr/vadr-models-calici  /opt/vadr/vadr-models-ebola   /opt/vadr/vadr-models-flu    /opt/vadr/vadr-models-rsv   /opt/vadr/vadr-models-zika
```

A larger list of vadr models can be found in [VADR's documentation](https://github.com/NLM-DIR/vadr/wiki/Available-VADR-model-files) for download and mounting/binding during runtime. An example for SARS-CoV-2 is below.

## Example Usage

```bash
# trim fasta file
fasta-trim-terminal-ambigs.pl input.consensus.fa > trimmed.fasta

# run v-annotate.pl using Flaviviridae model to annotate a Dengue viral genome
v-annotate.pl --split --cpu 1 --group Dengue --nomisc --noprotid \
    --mdir /opt/vadr/vadr-models-flavi/ --mkey flavi \
    trimmed.fasta \
    dengue-test-outdir

# run v-annotate.pl using Caliciviridae model to annotate a Norovirus viral genome
v-annotate.pl --split --cpu 1 --group Norovirus --nomisc --noprotid \
    --mdir /opt/vadr/vadr-models-calici/ --mkey calici \
    trimmed.fasta \
    noro-test-outdir

# run v-annotate.pl using the MPXV 1.7-2 library's recommended command to annotate an mpox genome
v-annotate.pl --nomisc --split --cpu 4 -r --glsearch --minimap2 -s \
    --r_lowsimok --r_lowsimxd 100 --r_lowsimxl 2000 \
    --alt_pass discontn,dupregin --s_overhang 1000 \
    --lowsim5seq 30 --lowsim3seq 30 \
    --mdir /opt/vadr/vadr-models-mpxv/ --mkey mpxv \
    mpox.fasta \
    mpox-test-outdir
```

### Downloading a model

```bash
# this image already contains the model libraries listed above
# other libraries and versions are listed in VADR's documentation (link above); download one and mount it at runtime
# example: SARS-CoV-2 models
wget https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/sarscov2/1.6.3-1/vadr-models-sarscov2-1.6.3-1.tar.gz
tar -xf vadr-models-sarscov2-1.6.3-1.tar.gz

# then mount this directory to VADRMODELDIR when running
# example with docker
docker run <user docker flags> -v $(pwd)/vadr-models-sarscov2-1.6.3-1:/opt/vadr/vadr-models staphb/vadr:1.8 <vadr command>
```
