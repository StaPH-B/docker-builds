# stacha container

Main tool: [sracha](https://github.com/rnabioco/sracha-rs)
  
Code repository: https://github.com/rnabioco/sracha-rs

Additional tools:
- none

Basic information on how to use this tool:
- executable: `sracha`
- help: `-h`, `--help`
- version: `-V`, `--version`
- description: Fast SRA downloader and FASTQ converter, written in pure Rust.
  
Full documentation: https://rnabioco.github.io/sracha-rs/

## Example Usage

```bash
# Download, convert, and compress
sracha get SRR28588231

# Download all runs from a BioProject
sracha get PRJNA675068

# Batch download from an accession list
sracha get --accession-list SRR_Acc_List.txt

# Just download
sracha fetch SRR28588231

# Convert a local .sra file
sracha fastq SRR28588231.sra

# Show accession info
sracha info SRR28588231

# Validate a downloaded file
sracha validate SRR28588231.sra
```

 