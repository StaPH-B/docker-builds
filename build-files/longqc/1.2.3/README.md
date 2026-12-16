# LongQC container

Main tool: [LongQC](https://github.com/yfukasawa/LongQC)
  
Code repository: https://github.com/yfukasawa/LongQC

<details>

<summary>Additional tools installed via pip:</summary>

```

Package         Version
--------------- -----------
cloudpickle     3.1.3
contourpy       1.4.0
cycler          0.12.1
edlib           1.3.9.post1
fonttools       4.69.1
h5py            3.16.0
Jinja2          3.1.6
joblib          1.6.0
kiwisolver      1.5.1
MarkupSafe      3.0.4
matplotlib      3.11.2
narwhals        2.31.0
numpy           2.5.5
packaging       26.4
pandas          3.1.2
pillow          13.0.0
pip             24.0
pyparsing       3.3.4
pysam           0.24.1
python-dateutil 4.0.0
scikit-learn    1.10.0
scipy           1.18.1
setuptools      68.1.2
threadpoolctl   3.8.0
tzdata          2026.6
wheel           0.42.0

```

</details>

Basic information on how to use this tool:
- executable: `longQC.py`, `longqc`, `LongQC`
- help: `-h`, `--help`
- version: `-v`, `--version`
- description: A tool for the data quality control of the PacBio and ONT long reads, and it has two functionalities: sample QC and platform QC.

Additional information:

Publication: https://pmc.ncbi.nlm.nih.gov/articles/PMC7144081/

LongQC: A Quality Control Tool for Third Generation Sequencing Long Read Data.
Yoshinori Fukasawa, Luca Ermini, Hai Wang, Karen Carty, Ming-Sin Cheung.
G3: Genes, Genomes, Genetics, 10(4): 1193-1196, 2020

## Example Usage

For inpatient persons using RS-II:
```bash
longQC.py sampleqc -x pb-rs2 -o out_dir input_reads.(fa,fq)
```
For Sequel:
```bash
longQC.py sampleqc -x pb-sequel -o out_dir input_reads.bam
```
For ONT (1D ligation):
```bash
longQC.py sampleqc -x ont-ligation -o out_dir input_reads.fq
```
For ONT (rapid):
```bash
longQC.py sampleqc -x ont-rapid -o out_dir input_reads.fq
```
