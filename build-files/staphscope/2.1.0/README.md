# StaphScope container

Main tool: [StaphScope](https://github.com/bbeckley-hub/staphscope-typing-tool)
  
Code repository: https://github.com/bbeckley-hub/staphscope-typing-tool

Additional tools:
- mlst version 2.35.0
- diamond version 2.1.10
- abricate version 1.4.0
- fastani version 1.33
- any2fasta version 0.8.1
- blast version 2.12.0+
- snippy version 4.6.0
- agrvate version 1.0.2
- seqkit version 2.14.0

<details>

<summary>Additional tools installed via pip:</summary>

```
Package            Version
------------------ ----------
beautifulsoup4     4.15.0
biopython          1.89
certifi            2026.11.20
charset-normalizer 3.5.3
click              8.5.1
configparser       7.3.0
contourpy          1.4.0
cycler             0.12.1
fonttools          4.69.1
idna               3.22
kiwisolver         1.5.1
lxml               6.2.1
matplotlib         3.11.2
mlstdb             1.3.1
narwhals           2.31.0
numpy              2.5.5
packaging          26.4
pandas             3.1.2
pillow             13.0.0
pip                24.0
plotly             7.2.0
psutil             7.2.2
pyparsing          3.3.4
python-dateutil    4.0.0
PyYAML             6.0.5
rauth              0.7.3
requests           2.34.2
scipy              1.18.1
seaborn            0.13.2
setuptools         68.1.2
soupsieve          4.1.5
staphscope         2.1.0
tqdm               4.70.2
typing_extensions  4.16.0
tzdata             2026.6
urllib3            2.8.1
wheel              0.42.0

```

</details>

Basic information on how to use this tool:
- executable: staphscope
- help: -h 
- version: -v
- description: |
> A species-optimized computational pipeline for rapid, accessible Staphylococcus aureus genotyping and surveillance

Additional information:

Container should contain abricate, amr, and mlst databases.
  
Full documentation: https://github.com/bbeckley-hub/staphscope-typing-tool

## Example Usage

```bash
# Single genome
staphscope -i genome.fasta -o results/

# Batch processing (24 genomes)
staphscope -i "*.fna" -o batch_results --threads 16
```
