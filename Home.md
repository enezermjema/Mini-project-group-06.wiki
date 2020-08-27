# Welcome to the Mini-project-group-06 wiki!


![image of lab lab](https://www.feedipedia.org/sites/default/files/images/lablab_seeds.jpg)


# Tools used in our project

##  Quality check (Nanopore raw reads, Illumina and Nanopore based Assembly)

1. nanoQC

## Trimming and removal of adapters

1. Porechop  version 0.2.4

##  Mapping to ONT reads to assembly

1. Minimap2  version 2.13

2. Ngmlr

##  Sorting, indexing and conversion between formats

1. samtools  version 1.9


##  Variant Calling

1. Freebayes version 1.0.2

2. Sniffles

## Variant calling metrics

1. rtg vcfstats

## Workflow language

1. Snakemake

## Installation commands

```
conda install python=3.6
conda config --add channels bioconda
conda config --add channels defaults
conda config --add channels conda-forge
conda install -y -c bioconda nanoqc
conda install -y -c bioconda porechop
conda install -y -c bioconda samtools
conda install -y -c bioconda minimap2
conda install -y -c bioconda ngmlr
conda install -y -c bioconda freebayes
conda install -y -c bioconda sniffles
conda install -y -c bioconda snakemake
conda install -y -c bioconda rtg-tools
```

