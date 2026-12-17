# Hepatypist container

Main tool: [Hepatypist](https://github.com/MASPHL-Bioinformatics/Hepatypist)
  
Code repository: https://github.com/MASPHL-Bioinformatics/Hepatypist

Additional tools:
- mafft version v7.505 (2022/Apr/10)
- blast version 2.12.0+
- fasttree version 2.1.11 


<details>

<summary>Additional tools installed via pip:</summary>

```

Package                   Version
------------------------- ----------
appdirs                   1.4.4
argparse-dataclass        2.0.0
attrs                     26.1.0
baltic                    0.3.0
biopython                 1.85
certifi                   2026.11.20
charset-normalizer        3.5.3
ConfigArgParse            1.10.2
connection-pool           0.0.3
contourpy                 1.4.0
cycler                    0.12.1
datrie                    0.8.2
docutils                  0.23.1
dpath                     2.2.0
ete3                      3.1.2
fastjsonschema            2.22.3
fonttools                 4.69.1
gitdb                     4.0.12
GitPython                 3.2.1
hepatypist                1.0.0
humanfriendly             10.1
idna                      3.22
Jinja2                    3.1.6
jsonschema                4.26.0
jsonschema-specifications 2025.9.1
jupyter_core              5.9.1
kiwisolver                1.5.1
loguru                    0.7.2
MarkupSafe                3.0.4
matplotlib                3.10.1
nbformat                  5.11.1
numpy                     2.5.5
packaging                 26.4
pandas                    2.2.3
pillow                    13.0.0
pip                       24.0
platformdirs              4.15.1
psutil                    7.2.2
PuLP                      2.7.0
pyparsing                 3.3.4
python-dateutil           4.0.0
pytz                      2026.6
PyYAML                    6.0.5
referencing               0.37.0
requests                  2.34.2
reretry                   0.11.8
rpds-py                   2026.9.1
seaborn                   0.13.2
setuptools                68.1.2
six                       1.16.0
smart_open                10.0.5
smmap                     5.0.3
snakemake                 7.32.4
stopit                    1.1.2
tabulate                  0.10.0
throttler                 1.2.3
toposort                  1.10
traitlets                 5.16.1
typing_extensions         4.16.0
tzdata                    2026.6
urllib3                   2.8.1
wheel                     0.42.0
wrapt                     2.5.2
yte                       1.9.5
```

</details>

Basic information on how to use this tool:
- executable: hepatypist
- help: --help
- version: N/A
- description: |

> Hepatypist is a molecular genotyping/clade assignment command-line tool. It is designed for hepatitis A subgenotyping based on the canonical CDC VP1-2B typing region.

Full documentation: https://github.com/MASPHL-Bioinformatics/Hepatypist/wiki

## Example Usage

```bash
hepatypist -q query.fasta -o /data/results -n 4
```
