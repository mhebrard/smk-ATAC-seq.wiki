* create default config that point to datafiles
```
touch configs/default.yaml
```
```yaml
# in /configs/default.yaml
samples:
    A: data/samples/A.fastq
    B: data/samples/B.fastq
    C: data/samples/C.fastq
```
* create rule that extract first lines of each datafile
```
touch rules/extract.smk
```
```py
# in /rules/extract.smk
rule extract:
    input:
        lambda wildcards: config["samples"][wildcards.sample]
    output:
        "results/extracts/{sample}.txt"
    shell:
        "head -n 3 {input} >> {output}"
```
* create rule that merge the files
```
touch rules/merge.smk
```
```py
# in merge.smk
rule merge:
    input:
        expand("results/extracts/{sample}.txt", sample=config["samples"])
    output:
        "results/merged/all.txt"
    shell:
        "cat {input} >> {output}"
```
* Edit the master file
```py
# in /Snakefile
# Load config
configfile: "configs/default.yaml"

# Target rule
rule all:
    input:
        "results/merged/all.txt"

# Includes
include: "rules/extract.smk",
include: "rules/merge.smk"
```
* test the workflow
```
snakemake -np
```
display the flow of job and the commands that will be executed but without running the scripts.
* generate Direct A-cyclic Graph
```
snakemake --dag | dot -Tsvg > dag.svg
```
create a file ```dag.svg``` that illustrate the workflow
* run the workflow
```
snakemake 
```
execute the workflow and generate ```results``` folder

-END-

Clone the project from [here](https://github.com/mhebrard/smk-ATAC-seq/tree/tutorial)
