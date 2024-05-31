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

* We do NOT recommend or support running GENTANGLE outside of a GNU/Linux platform —if you don't have a GNU/Linux box available, you can try to run into a GNU/Linux instance on a cloud computing platform, please see [in the cloud](https://github.com/BiosecSFA/gentangle/wiki/In-the-cloud) for further details. In particular, running GENTANGLE Singularity container on MacOS or Windows platforms by using a Linux virtual machine (VM) is NOT recommended and NOT supported. 
* The CUDA-compatible GPU card is recommended for accelerating the step of training some of the models when entangling new protein pairs, but it is not mandatory. The size of the storage required may be drastically reduced if the user skips the step of GENTANGLE that generates MSAs for the entanglement pair and provides their own alignment. 

## Installation (recommended procedure)

The preferred GENTANGLE installation and use is via the GENTANGLE Singularity container.

### Prerequisite: Singularity software
The GENTANGLE Singularity container encapsulates all the many required dependencies. Of course, you still need [Singularity](https://sylabs.io/singularity/) software to be able to run the container in your machine.  For running the GENTANGLE Singularity container, we recommend a recent Singularity version, at least 3.11.1. 

Singularity is usually installed on HPC systems, but an administrator may install it from [source](https://docs.sylabs.io/guides/latest/admin-guide/admin_quickstart.html#installation-from-source) or from [RPM/DEB packages](https://docs.sylabs.io/guides/latest/admin-guide/admin_quickstart.html#installation-from-rpm-deb-packages). Additional methods are detailed in the [installation section of the Admin Guide](https://docs.sylabs.io/guides/latest/admin-guide/installation.html) and quick installation in the [quick installation steps of the User Guide](https://docs.sylabs.io/guides/3.11/user-guide/quick_start.html#quick-installation-steps).

### GENTANGLE Singularity image download

You can download the image in two different versions:
* Default/CPU-only (~1.5GB), from either:
    * Sylabs public Singularity Cloud Library at [https://cloud.sylabs.io/library/khyox/gentangle/gentangle.sif] (https://cloud.sylabs.io/library/khyox/gentangle/gentangle.sif). The container should be accessible with the following command: 
      ```
      singularity pull gentangle.sif library://khyox/gentangle/gentangle.sif
      ```
* GPU-enabled (~15GB), from LLNL ftp server at [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle_gpu.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle_gpu.sif) using your preferred software supporting anonymous ftp download.

The GPU-enabled version has been built with explicit support for Nvidia/CUDA GPU platforms. While the training of MRF models can be done with just CPUs, it can be substantially accelerated when using a GPU. Please see below details about how to accomplish this in the **mrftrain** step of [[End-to-end example|Running-the-pipeline#End-to-end-example-for-an-entanglement]].

### GENTANGLE Singularity image inspection (optional)

You may inspect the metadata of the container with the next command:
```
singularity inspect gentangle.sif
```
Container version should be 1.0.0 or higher and build date April 2024 or later.

### GENTANGLE Singularity image verification (optional)

You may verify the PGP signature of the container with the next command:
```
singularity verify gentangle.sif
```

You should see something like the next output:
```
INFO:    Verifying image with PGP key material
[REMOTE]  Signing entity: Jose Manuel Marti (martimartine1@llnl.gov) <jse.mnl@gmail.com>
[REMOTE]  Fingerprint: 33E31B147E97CF7451D93A3C586F7D642537E104
Objects verified:
ID  |GROUP   |LINK    |TYPE
------------------------------------------------
1   |1       |NONE    |Def.FILE
2   |1       |NONE    |JSON.Generic
3   |1       |NONE    |JSON.Generic
4   |1       |NONE    |FS
INFO:    Verified signature(s) from image 'gentangle.sif'
``` 

If the verification fails, check your network and try again. If it keeps failing and your network is OK, try to download again the container. If the verification keeps failing or fails because mismatching signature, please don't continue and contact the authors.

## Installation (alternative procedure)

An unsupported alternative for GENTANGLE installation is cloning the repository and manually installing all the (many) dependencies. The GENTANGLE git repository includes several submodules, so please use the `--recursive` argument when cloning the repository:
```
git clone --recursive https://github.com/BiosecSFA/gentangle.git
```

## Next steps

0. Preparing the required [input](https://github.com/BiosecSFA/gentangle/wiki/input) of the pipeline. In addition, we also recommend that you check the documentation of [DATANGLE](https://github.com/BiosecSFA/gentangle/wiki/datangle) regarding prepared directory structure and pre-populated example data for GENTANGLE.
1. [Running the different steps of the pipeline via the GENTANGLE Singularity container](https://github.com/BiosecSFA/gentangle/wiki/Running-the-pipeline).
2. Understanding the [output](https://github.com/BiosecSFA/gentangle/wiki/output) of the pipeline.








