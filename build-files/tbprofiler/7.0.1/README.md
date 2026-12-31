# TBProfiler Container

Main tool: [TBProfiler](https://github.com/jodyphelan/TBProfiler)

The pipeline aligns reads to the H37Rv reference using bowtie2, BWA or minimap2 and then calls variants using bcftools. These variants are then compared to a drug-resistance database. It also predicts the number of reads supporting drug resistance variants as an insight into hetero-resistance.

## Database

This tool relies on a database to run. The version (AKA git commit hash) of the database that is included in the docker image is `52745ee7`. This is from the GitHub repository https://github.com/jodyphelan/tbdb. 

The command `tb-profiler list_db` will list the database information

```bash
$ tb-profiler list_db
who_v3  52745ee7        jodyphelan      Sat Nov 14 17:50:18 2026 -0300  /opt/conda/share/tbprofiler/who_v3
```

<details>

<summary>Additional tools installed via micromamba:</summary>

```
List of packages in environment: "/opt/conda"

  Name                       Version       Build                 Channel    
──────────────────────────────────────────────────────────────────────────────
  _openmp_mutex              4.5           20_gnu                conda-forge
  _python_abi3_support       1.0           hd8ed1ab_3            conda-forge
  alsa-lib                   1.2.16.1      h7cc23a3_1            conda-forge
  annotated-types            0.8.0         pyhd8ed1ab_0          conda-forge
  babel                      2.18.0        pyhcf101f3_1          conda-forge
  backports.zstd             1.7.0         py310hff74037_0       conda-forge
  bcftools                   1.23.1        hb2cee57_0            bioconda   
  bedtools                   2.31.1        h13024bc_3            bioconda   
  bitarray                   3.10.1        py310h139afa4_0       conda-forge
  bitstring                  4.4.0         pyhd8ed1ab_0          conda-forge
  boost-cpp                  1.85.0        h3c6214e_4            conda-forge
  brotli                     1.2.0         h505cf86_3            conda-forge
  brotli-bin                 1.2.0         h9908984_3            conda-forge
  brotli-python              1.2.0         py310h25d4438_3       conda-forge
  bwa                        0.7.19        h577a1d6_1            bioconda   
  bzip2                      1.0.8         hda65f42_10           conda-forge
  c-ares                     1.34.9        hebe6cf0_0            conda-forge
  ca-certificates            2026.11.20    hbd8a1cb_0            conda-forge
  cachetools                 5.5.2         pyhd8ed1ab_0          conda-forge
  cairo                      1.18.4        h3394656_0            conda-forge
  certifi                    2026.11.20    pyhd8ed1ab_0          conda-forge
  cffi                       2.1.1         py310hd4ea0ea_2       conda-forge
  charset-normalizer         3.5.3         h1114479_0            conda-forge
  cloudpickle                3.1.2         pyhcf101f3_1          conda-forge
  contourpy                  1.3.2         py310h3788b33_0       conda-forge
  cpython                    3.10.22       py310hd8ed1ab_0       conda-forge
  cycler                     0.12.1        pyhcf101f3_2          conda-forge
  delly                      1.3.3         h4d20210_1            bioconda   
  deprecation                2.1.0         pyh9f0ad1d_0          conda-forge
  docxcompose                2.2.0         pyhcf101f3_0          conda-forge
  docxtpl                    0.20.2        pyhcf101f3_0          conda-forge
  dsk                        2.3.3         h5ca1c30_7            bioconda   
  fastahack                  2016.07.2     h4ac6f70_6            bioconda   
  filelock                   3.32.5        pyhd8ed1ab_0          conda-forge
  font-ttf-dejavu-sans-mono  2.37          hab24e00_0            conda-forge
  font-ttf-inconsolata       3.000         h77eed37_0            conda-forge
  font-ttf-source-code-pro   2.038         h77eed37_0            conda-forge
  font-ttf-ubuntu            0.83          h77eed37_4            conda-forge
  fontconfig                 2.18.4        h4db4eae_0            conda-forge
  fonts-conda-ecosystem      1             0                     conda-forge
  fonts-conda-forge          1             hc364b38_1            conda-forge
  fonttools                  4.63.0        py310h3406613_0       conda-forge
  freebayes                  1.3.10        hbefcdb2_0            bioconda   
  freetype                   2.15.0        ha770c72_0            conda-forge
  gatk4                      4.6.2.0       py310hdfd78af_1       bioconda   
  giflib                     5.2.2         ha257d8a_1            conda-forge
  git                        2.56.1        pl5440hd619e0c_1      conda-forge
  graphite2                  1.3.15        h54a6638_1            conda-forge
  gsl                        2.7           he838d99_0            conda-forge
  h2                         4.4.1         pyhcf101f3_0          conda-forge
  harfbuzz                   12.2.0        h15599e2_0            conda-forge
  hpack                      4.2.0         pyhd8ed1ab_0          conda-forge
  htslib                     1.23          h566b1c6_0            bioconda   
  hyperframe                 6.1.0         pyhd8ed1ab_0          conda-forge
  icu                        75.1          he02047a_0            conda-forge
  idna                       3.19          pyhcf101f3_0          conda-forge
  is6110                     0.5.2         pyh106432d_0          bioconda   
  itol-config                0.1.0         pyhdfd78af_0          bioconda   
  jinja2                     3.1.6         pyhcf101f3_1          conda-forge
  joblib                     1.6.0         pyhcf101f3_0          conda-forge
  k8                         1.2           he8db53b_6            bioconda   
  kernel-headers_linux-64    6.12.0        he073ed8_6            conda-forge
  keyutils                   1.6.3         h7cc23a3_1            conda-forge
  kiwisolver                 1.5.1         py310he417ec5_0       conda-forge
  kmc                        3.2.4         h5814d7d_6            bioconda   
  krb5                       1.22.3        hcdfc7bb_1            conda-forge
  lcms2                      2.17          h717163a_0            conda-forge
  ld_impl_linux-64           2.46.1        default_hbd61a6d_103  conda-forge
  lerc                       4.3.0         he78707d_0            conda-forge
  libblas                    3.11.0        12_h4a7cf45_openblas  conda-forge
  libboost                   1.85.0        h0ccab89_4            conda-forge
  libboost-devel             1.85.0        h00ab1b0_4            conda-forge
  libboost-headers           1.85.0        ha770c72_4            conda-forge
  libbrotlicommon            1.2.0         h39a168f_3            conda-forge
  libbrotlidec               1.2.0         ha411449_3            conda-forge
  libbrotlienc               1.2.0         h018ffa1_3            conda-forge
  libcblas                   3.11.0        12_h0358290_openblas  conda-forge
  libcups                    2.3.3         h7a8fb5f_6            conda-forge
  libcurl                    8.23.0        ha042cf0_0            conda-forge
  libdeflate                 1.22          hb9d3cd8_0            conda-forge
  libedit                    3.1.20260512  pl5321h373387f_0      conda-forge
  libev                      4.33          h280c20c_3            conda-forge
  libexpat                   2.11.0        hd2095e1_0            conda-forge
  libffi                     3.7.0         h81df57d_1            conda-forge
  libfreetype                2.15.0        ha770c72_0            conda-forge
  libfreetype6               2.15.0        h5e6c136_0            conda-forge
  libgcc                     16.2.0        ha9f2e26_8            conda-forge
  libgcc-ng                  16.2.0        h69a702a_8            conda-forge
  libgfortran                16.2.0        h69a702a_8            conda-forge
  libgfortran5               16.2.0        h6b99dfc_8            conda-forge
  libglib                    2.90.2        hb382ddc_0            conda-forge
  libgomp                    16.2.0        he0feb66_8            conda-forge
  libiconv                   1.18          h0cb94f2_3            conda-forge
  libidn2                    2.3.8         h836dfbd_4            conda-forge
  libjpeg-turbo              3.2.1         h7cc23a3_0            conda-forge
  liblapack                  3.11.0        12_h47877c9_openblas  conda-forge
  liblzma                    5.8.5         h7cc23a3_0            conda-forge
  liblzma-devel              5.8.5         h7cc23a3_0            conda-forge
  libnghttp2                 1.71.0        hc5e5977_1            conda-forge
  libnsl                     2.0.1         hb9d3cd8_1            conda-forge
  libopenblas                0.3.34        pthreads_hf13c14d_2   conda-forge
  libpng                     1.6.59        h922cc85_0            conda-forge
  libpsl                     0.23.1        hb13e988_3            conda-forge
  libsqlite                  3.53.4        h0737f62_102          conda-forge
  libssh2                    1.11.1        h1814cea_3            conda-forge
  libstdcxx                  16.2.0        h934c35e_8            conda-forge
  libstdcxx-ng               16.2.0        hdf11a46_8            conda-forge
  libtiff                    4.7.0         hc4654cb_2            conda-forge
  libunistring               1.5           hcfc3c73_1            conda-forge
  libuuid                    2.42.4        hcfc3c73_1            conda-forge
  libwebp-base               1.6.0         hd42ef1d_1            conda-forge
  libxcb                     1.17.0        hb83e432_3            conda-forge
  libxcrypt                  4.4.38        h280c20c_0            conda-forge
  libxml2                    2.15.1        h26afc86_0            conda-forge
  libxml2-16                 2.15.1        ha9997c6_0            conda-forge
  libxslt                    1.1.43        h711ed8c_1            conda-forge
  libzlib                    1.3.2         hc0fcb76_4            conda-forge
  lofreq                     2.1.5         py310h4966b78_15      bioconda   
  lxml                       6.1.2         py310h04e47aa_0       conda-forge
  markdown-it-py             4.3.0         pyhd8ed1ab_0          conda-forge
  markupsafe                 3.0.3         py310h3406613_1       conda-forge
  matplotlib-base            3.10.9        py310hfde16b3_0       conda-forge
  mdurl                      0.1.2         pyhd8ed1ab_1          conda-forge
  minimap2                   2.31          h118bc1c_0            bioconda   
  munkres                    1.1.4         pyhd8ed1ab_1          conda-forge
  ncurses                    6.6           hdb14827_1            conda-forge
  numpy                      2.2.6         py310hefbff90_0       conda-forge
  openjdk                    25.0.1        h5755bd7_0            conda-forge
  openjpeg                   2.5.3         h55fea9a_1            conda-forge
  openssl                    3.6.5         h781a0a9_0            conda-forge
  packaging                  26.4          pyhc364b38_0          conda-forge
  pandas                     2.3.3         py310h0158d43_2       conda-forge
  parallel                   20260922      hd8ed1ab_0            conda-forge
  pathogen-profiler          5.5.0         pyhdfd78af_0          bioconda   
  pcre2                      10.49         h8b3dc9c_0            conda-forge
  perl                       5.44.0        1_h7cc23a3_perl5      conda-forge
  pillow                     11.3.0        py310h6557065_3       conda-forge
  pilon                      1.24          hdfd78af_0            bioconda   
  pip                        26.2.1        pyh8b19718_0          conda-forge
  pixman                     0.46.4        h54a6638_3            conda-forge
  pthread-stubs              0.4           h7cc23a3_1004         conda-forge
  pycparser                  3.0           pyhcf101f3_0          conda-forge
  pydantic                   2.13.5        pyhcf101f3_0          conda-forge
  pydantic-core              2.46.5        py310hbfe5df0_1       conda-forge
  pygments                   2.21.0        pyhcf101f3_0          conda-forge
  pyparsing                  3.3.2         pyhcf101f3_0          conda-forge
  pysam                      0.23.3        py310h64e62c9_1       bioconda   
  pysocks                    1.7.1         pyha55dd90_7          conda-forge
  python                     3.10.22       h267e890_0_cpython    conda-forge
  python-dateutil            2.9.0.post0   pyhe01879c_2          conda-forge
  python-docx                1.2.0         pyhff2d567_0          conda-forge
  python-gil                 3.10.22       hd8ed1ab_0            conda-forge
  python-tzdata              2026.3        pyhd8ed1ab_0          conda-forge
  python_abi                 3.10          9_cp310               conda-forge
  pytz                       2026.3.post1  pyhcf101f3_0          conda-forge
  pyyaml                     6.0.3         py310h3406613_1       conda-forge
  qhull                      2020.2        haf43d43_6            conda-forge
  readline                   8.3           h45f7bd0_2            conda-forge
  requests                   2.34.2        pyhcf101f3_0          conda-forge
  rich                       15.0.0        pyhcf101f3_0          conda-forge
  rich-argparse              1.8.0         pyhd8ed1ab_0          conda-forge
  samclip                    0.4.0         hdfd78af_1            bioconda   
  samtools                   1.23          h96c455f_0            bioconda   
  scipy                      1.15.2        py310h1d65ade_0       conda-forge
  screed                     1.1.3         pyhd8ed1ab_0          conda-forge
  seqkit                     2.14.0        hb192632_0            bioconda   
  seqlib                     1.2.0         hbefcdb2_0            bioconda   
  setuptools                 84.0.0        pyh332efcf_0          conda-forge
  six                        1.17.0        pyhe01879c_1          conda-forge
  snpeff                     5.2           hdfd78af_3            bioconda   
  sourmash                   4.8.14        hdfd78af_0            bioconda   
  sourmash-minimal           4.8.14        py310h3f40857_1       conda-forge
  sylph                      1.1.0         hb42e459_0            bioconda   
  sysroot_linux-64           2.39          hc4b9eeb_6            conda-forge
  tabixpp                    1.1.2         hbefcdb2_4            bioconda   
  tb-profiler                7.0.1         pyhdfd78af_0          bioconda   
  tibs                       0.5.7         py310h72bf493_1       conda-forge
  tk                         8.6.13        noxft_h1df4ec4_4      conda-forge
  tomli                      2.4.1         pyhcf101f3_0          conda-forge
  tqdm                       4.70.0        pyh8f84b5b_0          conda-forge
  trimmomatic                0.42          hdfd78af_0            bioconda   
  typing-extensions          4.16.0        h69aa097_0            conda-forge
  typing-inspection          0.4.4         pyhcf101f3_0          conda-forge
  typing_extensions          4.16.0        pyhcf101f3_0          conda-forge
  tzdata                     2026e         h5d301ff_0            conda-forge
  unicodedata2               17.0.1        py310h7c4b9e2_0       conda-forge
  urllib3                    2.7.0         pyhd8ed1ab_0          conda-forge
  vcflib                     1.0.14        h34261f4_0            bioconda   
  wget                       1.25.0        hd86c2a7_2            conda-forge
  wheel                      0.48.0        pyhd8ed1ab_0          conda-forge
  xorg-libice                1.1.2         h280c20c_0            conda-forge
  xorg-libsm                 1.2.6         h0d788c3_1            conda-forge
  xorg-libx11                1.8.14        hb83e432_0            conda-forge
  xorg-libxau                1.0.12        h7cc23a3_2            conda-forge
  xorg-libxdmcp              1.1.5         h7cc23a3_2            conda-forge
  xorg-libxext               1.3.7         h7cc23a3_1            conda-forge
  xorg-libxfixes             6.0.2         h7cc23a3_1            conda-forge
  xorg-libxi                 1.8.4         h7cc23a3_0            conda-forge
  xorg-libxrandr             1.5.5         h7cc23a3_1            conda-forge
  xorg-libxrender            0.9.13        h7cc23a3_0            conda-forge
  xorg-libxt                 1.3.1         h7cc23a3_1            conda-forge
  xorg-libxtst               1.2.6         h7cc23a3_0            conda-forge
  xz                         5.8.5         h82af818_0            conda-forge
  xz-gpl-tools               5.8.5         h82af818_0            conda-forge
  xz-tools                   5.8.5         h7cc23a3_0            conda-forge
  yaml                       0.2.7         hebe6cf0_0            conda-forge
  zlib                       1.3.2         hc0fcb76_4            conda-forge
  zstd                       1.5.7         hb78ec9c_7            conda-forge
```

## Example Usage

Run whole pipeline on Illumina paired-end reads:

```bash
tb-profiler profile -1 ERR1664619_1.fastq.gz -2 ERR1664619_2.fastq.gz -t 4 -p ERR1664619 --txt
```

Make alternative database:

```bash
tb-profiler create_db --prefix <new_library_name>
tb-profiler load_library --prefix <new_library_name>
```

## Updates

Release 5.0.1 implemented sqlite3 database locking with https://py-filelock.readthedocs.io/en/latest/index.html. This should fix issues using it over network filing systems (NFS). For more information, official documentation can be found [here.](https://jodyphelan.gitbook.io/tb-profiler/)
