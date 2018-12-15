## [Goal](Home) - Setup - Progress

### Setup on Windows
[VirtualBox](https://www.virtualbox.org/) is a tool to run virtual OS. It allows us to run a Linux distribution as a software on our windows machine.

[Vagrant](https://www.vagrantup.com/) is a tool to manage virtual environment. It will allows us to run the virtual OS without graphic interface and communicate with Linux via Command Line Interface and ssh.

* Download VirtualBox

* Download Vagrant
* Install Vagrant

Install virtual box
install box ubuntu/bionic64

### Setup on Linux
# How to create a workflow with [Snakemake](https://snakemake.readthedocs.io/en/stable/index.html)

* On Windows, please use [Vagrant](https://www.vagrantup.com/) (tutorial TODO)
* Install [Miniconda](https://conda.io/miniconda.html)
```sh
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sudo bash Miniconda3-latest-Linux-x86_64.sh
```
* Reconfigure bash

do not add conda to your PATH but activate conda base instead
```sh
# in ~/.bashrc
# export PATH="/opt/conda/bin:$PATH"
. /opt/conda/etc/profile.d/conda.sh
conda activate base
```
* Create conda environment
```sh
mkdir envs
touch envs/smk-tuto.yaml
```
```yaml
# in /envs/smk-tuto.yaml
channels:
  - bioconda
  - conda-forge
dependencies:
  - snakemake-minimal =5.2.4
  - python =3.6
  - jinja2 =2.10
  - networkx =2.1
  - matplotlib =2.2.3
  - graphviz =2.38.0
  - bcftools =1.9
  - samtools =1.9
  - bwa =0.7.17
  - pysam =0.15.0
```

* create the environment
```
conda env create --name smk-tuto --file envs/smk-tuto.yaml
```
* activate the environment
```
source activate smk-tuto
```
* download data from [this repo](https://bitbucket.org/snakemake/snakemake-tutorial)

* create first rule
```
touch /rules/bwa_map.smk
```
```py
# in /rules/bwa_map.smk
rule bwa_map:
    input:
        "data/genome.fa",
        "data/samples/A.fastq"
    output:
        "mapped_reads/A.bam"
    shell:
        "bwa mem {input} | samtools view -Sb - > {output}"
```

* create the snakemake master file
```
touch Snakefile
```
```
# in /Snakefile
rule all:
  input:
    "mapped_reads/A.bam"

include: "rules/bwa_map.smk"
```

* check the workflow (dry run or generate a trace without running the scripts)
```
snakemake -np
```
* run the workflow
```
snakemake
```
