# GENTANGLE

Welcome to the GENTANGLE wiki! 

Here you can find useful links and updated documentation about GENTANGLE (Gene Tuples ArraNGed in overLapping Elements), a high performance containerized pipeline for the computational design of two overlapping genes translated in different reading frames of the genome. GENTANGLE can be used to design and test gene entanglements for microbial engineering projects using arbitrary sets of user specified gene pairs.

[CAMEOX (CAMEOs eXtended)](https://github.com/BiosecSFA/CAMEOX), a parallelized and enhanced version of [CAMEOS](https://github.com/wanglabcumc/CAMEOS), is at the core of the GENTANGLE pipeline. Details about the different parts of the pipeline and how to use them to obtain and analyze entangled variants are provided in the different pages of this wiki. For licensing information please see the repository.

## Requirements

As with many pieces of software, the requirement of the GENTANGLE pipeline depends on the use case. If the target are generating tens of thousands of entangled variants for many proteins-pairs in a reasonable amount of time, an HPC platform is almost unavoidable. For less demanding use cases, a multi-core Linux machine should be enough. 

GENTANGLE's Singularity container comes in two flavors, the standard (CPU-only) and the GPU, which provides explicit support for Nvidia/CUDA.

### Minimum configuration 

* Operating system: GNU/Linux (native or via virtual machine)
* Storage: 3 GB when using pre-built MSA for the gene pairs
* Container: only `gentangle` Singularity image

### Preferred configuration

* Operating system: GNU/Linux
* CPU: multi-core processor
* Storage: 200 GB of free space if building MSA from scratch, 20 GB of free space otherwise but when using the `gentangle_gpu` Singularity image.
* GPU: if GPU acceleration is desired when training the MRF models, a CUDA-compatible GPU card is required and then the `gentangle_gpu` Singularity image should be used.

### Alternative configurations

While we don't support these configurations, the software can be run on Mac and Windows platforms, concretely, by using a Linux virtual machine (VM) able to run the Singularity container. The CUDA-compatible GPU card is recommended for accelerating the step of training some of the models when entangling new protein pairs, but it is not mandatory. The size of the storage required may be drastically reduced if the user skips the step of GENTANGLE that generates MSAs for the entanglement pair and provides their own alignment. 

## Installation

### Preferred procedure

The preferred GENTANGLE installation and use is via the GENTANGLE Singularity container.

#### Requisites

Singularity v3.11.1 or higher is required for running the GENTANGLE Singularity container. If Singularity is not already installed in your system, you can follow the [Singularity installation guide](https://docs.sylabs.io/guides/latest/admin-guide/installation.html).

#### Steps
The suggested installation procedure for GENTANGLE requires following the next two independent steps:
* Cloning the [DATANGLE repository](https://github.com/BiosecSFA/datangle.git) to create a compatible directory structure pre-populated with input/output data examples:
```
git clone https://github.com/BiosecSFA/datangle.git
```
For further details about DATANGLE, please visit the [[DATANGLE|DATANGLE]] wiki page.
* You can download the GENTANGLE Singularity image from [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif) (anonymous ftp download supported). 

### Alternative procedure

An unsupported alternative for GENTANGLE installation is cloning the repository and manually installing all the (many) dependencies. The GENTANGLE git repository includes several submodules, so please use the `--recursive` argument when cloning the repository:
```
git clone --recursive https://github.com/BiosecSFA/gentangle.git
```

## Next steps

0. Preparing the required [[input|input]] of the pipeline. In addition, we also recommend that you check the documentation of [[DATANGLE|DATANGLE]] regarding prepared directory structure and pre-populated example data for GENTANGLE.
1. Running the different steps of the pipeline via the [[GENTANGLE Singularity container|Singularity]].
2. Understanding the [[output|output]] of the pipeline.








