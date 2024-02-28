# DATANGLE 

The [DATANGLE](https://github.com/BiosecSFA/DATANGLE) (DATA for genTANGLE) repository contains data for [GENTANGLE](https://github.com/BiosecSFA/gentangle) protein entanglement pipeline. 

## Overview

The purpose of DATANGLE is providing both a prepared directory structure and pre-populated example data for GENTANGLE. This data can be used in examples to quickly run the different entry points on GENTANGLE's Singularity container (please see details [here](https://github.com/BiosecSFA/gentangle/wiki/Singularity)). It is important to bind the local directory containing the data with a specific directory within the container (see details below). In the examples below in this wiki page, we will assume that you have installed DATANGLE in `/path/datangle` where `/path` is whatever path you may have chosen.

## Required data for running GENTANGLE

### Getting DATANGLE repo 

The DATANGLE repo will provide the necessary files and file structures to run the GENTANGLE pipeline. You can download it using git:
```git clone https://github.com/BiosecSFA/datangle.git```


__NOTE__: If you are not entangling your own genes of interest and are testing the CAMEOX pipeline with the two genes the original CAMEOS paper presented (infA and aroB), you can use pre-built MSA and trained HMM/MRF models suited for CAMEOX, all available in the DATANGLE repository. You will not need to download the protein database or specify custom input gene sequences. You can generate entanglement proposals using the DATANGLE pre-build and pre-computed CAMEOX required files for this example. (see Getting DATANGLE example files)

### Getting the protein database

A protein database is required for finding sequences homologous to your genes of interest in order to build the protein multiple sequence alignments required by CAMEOS. If you are entangling your own genes and not testing the pipeline using our provided examples, you will need to download [Uniprot's UniRef100 or UniRef90 databases](https://www.uniprot.org/help/uniref) and place it/them at the `/path/datangle/dbs` directory. They are huge databases so you will need some free space for them. uniref90.fasta for example is 81G as of Febuary 2024. 

### Custom input gene sequence 

In order to specify the two gene you'd like to entangle using CAMEOX, you need to create the fasta files containing their protein sequences. In our example, `gene1` is named `infA_pf5_uref100`. 

```
mkdir /path/datatangle/msas/gene1/
mv gene1.refseq.fa /path/datatangle/msas/gene1/
```

`gene1.refseq.fa` is a standard fasta file containing the protein sequence of gene1, with header `>gene1`

You will specify the second gene with the same procedure. You can replace gene1 with any unique name of your gene, but they need to be consistent in the path, filename and fasta header. 

### Getting DATANGLE example files

Depending on the version of git and the git-lfs extension that you have in your system, you may need to run additional commands to download the pre-computed example files for infA and aroB. This step is not required if you are entangling your own genes of interest and have downloaded the protein database and specified custom input gene sequences. 
```
git lfs install
git lfs pull
```
Check the size of the next large data files:

`/path/datangle/jlds/aroB_pf5_uref100.jld` ~ 451 MB

`/path/datangle/jlds/infA_pf5_uref100.jld` ~ 17.5 MB
