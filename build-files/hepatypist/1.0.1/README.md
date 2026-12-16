# Hepatypist container

Main tool: [Hepatypist](https://github.com/MASPHL-Bioinformatics/Hepatypist)
  
Code repository: https://github.com/MASPHL-Bioinformatics/Hepatypist

Additional tools:
- mafft version
- blast version
- fasttree version


<details>

<summary>Additional tools installed via pip:</summary>

```

Package                   Version
------------------------- ------------
attrs                     26.1.0
bcbio-gff                 0.7.1
biopython                 1.87
contourpy                 1.3.3
cvxopt                    1.3.3
cycler                    0.12.1
fonttools                 4.62.1
isal                      1.8.0
isodate                   0.7.2
jsonschema                4.26.0
jsonschema-specifications 2025.9.1
kiwisolver                1.5.0
matplotlib                3.10.8
networkx                  3.6.1
nextstrain-augur          33.0.1
numpy                     2.4.4
packaging                 26.0
pandas                    2.3.3
phylo-treetime            0.11.5
pillow                    12.2.0
pip                       25.0.1
pyfastx                   2.3.0
pyparsing                 3.3.2
python-calamine           0.6.2
python-dateutil           2.9.0.post0
pytz                      2026.1.post1
PyYAML                    6.0.3
referencing               0.37.0
rpds-py                   0.30.0
scipy                     1.17.1
six                       1.17.0
typing_extensions         4.15.0
tzdata                    2026.1
xopen                     2.0.2
zlib-ng                   1.0.0
zstandard                 0.25.0

```

</details>

Basic information on how to use this tool:
- executable: <tool>
- help: <-h>
- version: <-v>
- description: <tool does something>

Additional information:

<Container contains X database at Y>
  
Full documentation: link to documentation or wiki

## Example Usage

```bash
<how creator of the dockerfile uses it>
```

  
Main tool: hepatypist   Code repository: https://github.com/MASPHL-Bioinformatics/Hepatypist   Additional tools:ncbi-blast+: installed from apt (ncbi-blast+)mafft: installed from apt (mafft)fasttree: installed from apt (fasttree)snakemake, pandas, biopython, baltic, ete3, matplotlib, seaborn, loguruBasic information on how to use this tool:executable: hepatypisthelp: --helpversion: --version (or check hepatypist/__init__.py / pyproject.toml for package version)description: Command-line tool for Hepatitis A virus (HAV) subgenotyping and phylogenetic placement using BLAST sequence metrics and phylogenetic trees.Additional information:Container includes packaged reference data under the installed hepatypist package (hepatypist/data/blastdb/refdb*, hepatypist/data/refstats.tsv, and default reference FASTA/alignment files) along with Snakemake workflow rules in hepatypist/workflow/.   Full documentation: https://github.com/MASPHL-Bioinformatics/Hepatypist/wiki   Example UsageBashhepatypist -q query.fasta -o /data/results -n 4
```[cite: 1]