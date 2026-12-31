# Clair3 container

Main tool: [clair3](https://github.com/HKU-BAL/Clair3)


<details>
<summary>Additional tools installed via micromamba:</summary> 

```
List of packages in environment: "/opt/conda"

  Name                 Version       Build                 Channel    
────────────────────────────────────────────────────────────────────────
  Jinja2               3.1.6         pypi_0                pypi       
  MarkupSafe           3.0.3         pypi_0                pypi       
  _openmp_mutex        4.5           20_gnu                conda-forge
  amply                0.1.7         pyhd8ed1ab_0          conda-forge
  backports.zstd       1.8.1         py311hdac8cdf_0       conda-forge
  biopython            1.88          py311h0d48ccd_3       conda-forge
  boost-cpp            1.85.0        h3c6214e_4            conda-forge
  bzip2                1.0.8         hda65f42_10           conda-forge
  c-ares               1.34.9        hebe6cf0_0            conda-forge
  ca-certificates      2026.11.20    hbd8a1cb_0            conda-forge
  cffi                 2.1.1         pypi_0                pypi       
  coin-or-cbc          2.10.13       h4d16d09_1            conda-forge
  coin-or-cgl          0.60.10       hc46dffc_1            conda-forge
  coin-or-clp          1.17.11       hc03379b_1            conda-forge
  coin-or-osi          0.108.12      hf4fecb4_1            conda-forge
  coin-or-utils        2.11.13       hc93afbd_1            conda-forge
  docutils             0.23.1        pyh5ded981_0          conda-forge
  filelock             4.2.4         pypi_0                pypi       
  fsspec               2026.9.0      pypi_0                pypi       
  h5py                 3.16.0        pypi_0                pypi       
  hdf5plugin           7.1.0         pypi_0                pypi       
  htslib               1.25          ha79157c_0            bioconda   
  icu                  75.1          he02047a_0            conda-forge
  importlib-metadata   10.0.0        pyh5ded981_0          conda-forge
  isa-l                2.32.1        hb03c661_0            conda-forge
  keyutils             1.6.3         h7cc23a3_1            conda-forge
  krb5                 1.22.3        hcdfc7bb_1            conda-forge
  ld_impl_linux-64     2.46.1        default_hbd61a6d_103  conda-forge
  libblas              3.11.0        12_h4a7cf45_openblas  conda-forge
  libboost             1.85.0        h0ccab89_4            conda-forge
  libboost-devel       1.85.0        h00ab1b0_4            conda-forge
  libboost-headers     1.85.0        ha770c72_4            conda-forge
  libcblas             3.11.0        12_h0358290_openblas  conda-forge
  libcurl              8.23.0        ha042cf0_0            conda-forge
  libdeflate           1.25          hd45a770_1            conda-forge
  libedit              3.1.20260512  pl5321h373387f_0      conda-forge
  libev                4.33          h280c20c_3            conda-forge
  libexpat             2.11.0        hd2095e1_0            conda-forge
  libffi               3.7.0         h81df57d_1            conda-forge
  libgcc               16.2.0        ha9f2e26_8            conda-forge
  libgcc-ng            16.2.0        h69a702a_8            conda-forge
  libgfortran          16.2.0        h69a702a_8            conda-forge
  libgfortran5         16.2.0        h6b99dfc_8            conda-forge
  libgomp              16.2.0        he0feb66_8            conda-forge
  liblapack            3.11.0        12_h47877c9_openblas  conda-forge
  liblapacke           3.11.0        12_h6ae95b6_openblas  conda-forge
  liblzma              5.8.5         h7cc23a3_0            conda-forge
  liblzma-devel        5.8.5         h7cc23a3_0            conda-forge
  libnghttp2           1.71.0        hc5e5977_1            conda-forge
  libnsl               2.0.1         hb9d3cd8_1            conda-forge
  libopenblas          0.3.34        pthreads_hf13c14d_2   conda-forge
  libpsl               0.23.1        hb13e988_3            conda-forge
  libpython            3.11.17       h0c77377_1_cpython    conda-forge
  libsqlite            3.53.4        h0737f62_102          conda-forge
  libssh2              1.11.1        h1814cea_3            conda-forge
  libstdcxx            16.2.0        h934c35e_8            conda-forge
  libstdcxx-ng         16.2.0        hdf11a46_8            conda-forge
  libuuid              2.42.4        hcfc3c73_1            conda-forge
  libxcrypt            4.4.38        h280c20c_0            conda-forge
  libzlib              1.3.2         hc0fcb76_4            conda-forge
  lightning-utilities  0.15.3        pypi_0                pypi       
  mpmath               1.3.0         pypi_0                pypi       
  ncurses              6.6           hdb14827_1            conda-forge
  networkx             3.6.1         pyhcf101f3_0          conda-forge
  numexpr              2.14.2        pypi_0                pypi       
  numpy                2.4.6         py311h2e04523_0       conda-forge
  openssl              3.6.5         h781a0a9_0            conda-forge
  packaging            26.4          pyhc364b38_0          conda-forge
  parallel             20260922      hd8ed1ab_0            conda-forge
  pbzip2               1.1.13        h1fcc475_2            conda-forge
  perl                 5.44.0        1_h7cc23a3_perl5      conda-forge
  pigz                 2.8           h421ea60_2            conda-forge
  pillow               13.0.0        pypi_0                pypi       
  pip                  26.3.1        pyh8b19718_0          conda-forge
  pulp                 3.3.2         pyh3697e0e_0          conda-forge
  pycparser            3.12          pypi_0                pypi       
  pyfaidx              0.9.4         pyhdfd78af_0          bioconda   
  pyparsing            3.3.3         pyh5ded981_0          conda-forge
  pysam                0.24.1        py311h5f69268_0       bioconda   
  python               3.11.17       h5f976f7_1_cpython    conda-forge
  python-isal          1.9.1         py311h0d48ccd_1       conda-forge
  python-zlib-ng       1.1.0         py311haf77c50_1       conda-forge
  python_abi           3.11          9_cp311               conda-forge
  pyvcf3               1.0.4         py311haab0aaa_0       bioconda   
  readline             8.3           h45f7bd0_2            conda-forge
  samtools             1.25          h9dcdb79_0            bioconda   
  scipy                1.17.1        py311hbe70eeb_1       conda-forge
  setuptools           84.2.1        pyhe730653_0          conda-forge
  six                  1.17.0        pyhe01879c_1          conda-forge
  sympy                1.14.0        pypi_0                pypi       
  tk                   8.6.13        noxft_h1df4ec4_4      conda-forge
  torch                2.15.0+cpu    pypi_0                pypi       
  torchmetrics         1.9.0         pypi_0                pypi       
  torchvision          0.29.2+cpu    pypi_0                pypi       
  tqdm                 4.70.1        pypi_0                pypi       
  typing_extensions    4.16.0        pypi_0                pypi       
  tzdata               2026e         h5d301ff_0            conda-forge
  uv                   0.13.15       pypi_0                pypi       
  whatshap             2.8           py311h3cb736e_1       bioconda   
  wheel                0.48.0        pyhd8ed1ab_0          conda-forge
  xopen                2.1.0         pyh707e725_0          conda-forge
  xz                   5.8.5         h82af818_0            conda-forge
  xz-gpl-tools         5.8.5         h82af818_0            conda-forge
  xz-tools             5.8.5         h7cc23a3_0            conda-forge
  zipp                 4.1.2         pyh5ded981_0          conda-forge
  zlib                 1.3.2         hc0fcb76_4            conda-forge
  zlib-ng              2.3.3         hce19668_1            conda-forge
  zstd                 1.5.7         hb78ec9c_7            conda-forge
```
</details>
</br>

Code repository: https://github.com/HKU-BAL/Clair3

Basic information on how to use this tool:
- executable: run_clair3.sh
- help: `-h`, `--help`
- version: `-v`, `--version`
- description: A germline small variant caller for long-reads.

Additional information:

- This container includes the following models in `/clair3/models` and `/opt/models`
- This container has no GPU support!

List of models:
```
hifi
hifi_revio
hifi_sequel2
ilmn
ont
ont_guppy5
r1041_e82_400bps_hac_v410
r1041_e82_400bps_hac_v500
r1041_e82_400bps_hac_v520_with_mv
r1041_e82_400bps_hac_v600_with_mv
r1041_e82_400bps_hac_with_mv
r1041_e82_400bps_sup_v410
r1041_e82_400bps_sup_v430_bacteria_finetuned
r1041_e82_400bps_sup_v500
r1041_e82_400bps_sup_v520_with_mv
r1041_e82_400bps_sup_with_mv
r941_prom_hac_g360+g422
r941_prom_sup_g5014
robots.txt
```

Full documentation: https://github.com/HKU-BAL/Clair3

## Example Usage

```bash
run_clair3.sh \
  --bam_fn=${BAM} \
  --ref_fn=${REF} \
  --threads=${THREADS} \  		     
  --platform="ont" \               ## options: {ont,hifi,ilmn}
  --model_path=${MODEL_PREFIX} \   ## absolute model path prefix
  --output=${OUTPUT_DIR}           ## absolute output path prefix
## pileup output file: ${OUTPUT_DIR}/pileup.vcf.gz
## full-alignment output file: ${OUTPUT_DIR}/full_alignment.vcf.gz
## Clair3 final output file: ${OUTPUT_DIR}/merge_output.vcf.gz
```
