# PseudoScope container

Main tool: [pseudoscope](https://github.com/bbeckley-hub/pseudoscope)
  
Code repository: https://github.com/bbeckley-hub/pseudoscope

Additional tools:
- mlst version 2.35.0
- diamond version 2.1.10
- abricate version 1.4.0
- fastani version 1.33
- any2fasta version 0.8.1
- blast version 2.12.0+
- pasty version 2.2.1
- camlhmp version 1.1.4

<details>

<summary>Additional tools installed via pip:</summary>

```
Package            Version
------------------ ----------
beautifulsoup4     4.15.0
biopython          1.89
camlhmp            1.1.4
certifi            2026.11.20
charset-normalizer 3.5.3
click              8.5.1
cloudpickle        3.1.3
coloredlogs        15.0.1
contourpy          1.4.0
cycler             0.12.1
executor           23.2
fasteners          0.20
fonttools          4.69.1
humanfriendly      10.1
idna               3.22
joblib             1.6.0
kiwisolver         1.5.1
lxml               6.2.1
markdown-it-py     4.4.0
matplotlib         3.11.2
mdurl              0.1.2
narwhals           2.31.0
networkx           3.7
numpy              2.5.5
packaging          26.4
pandas             3.1.2
pillow             13.0.0
pip                24.0
plotly             7.2.0
property-manager   3.0
pseudoscope        1.3.0
psutil             7.2.2
Pygments           2.21.0
pyparsing          3.3.4
python-dateutil    4.0.0
PyYAML             6.0.5
requests           2.34.2
rich               13.9.4
rich-click         1.9.9
scikit-learn       1.10.0
scipy              1.18.1
seaborn            0.13.2
setuptools         68.1.2
six                1.17.0
soupsieve          4.1.5
threadpoolctl      3.8.0
tqdm               4.70.2
typing_extensions  4.16.0
tzdata             2026.6
urllib3            2.8.1
verboselogs        1.7
wheel              0.42.0

```

</details>

Basic information on how to use this tool:
- executable: pseudoscope
- help: -h 
- version: -v
- description: |
> A species-optimized computational pipeline for rapid, accessible Pseudomonas aeruginosa genomic surveillance

Additional information:

Container should contain abricate, amr, and mlst databases.
  
Full documentation: https://github.com/bbeckley-hub/pseudoscope

## Example Usage

```bash
# Single genome
pseudoscope -i genome.fasta -o results/

# Batch processing (24 genomes)
pseudoscope -i "*.fna" -o batch_results --threads 16
```
