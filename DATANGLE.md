# DATANGLE 

The [DATANGLE](https://github.com/BiosecSFA/DATANGLE) (DATA for genTANGLE) repository contains data for [GENTANGLE](https://github.com/BiosecSFA/gentangle) protein entanglement pipeline. 

## Overview

The purpose of DATANGLE is providing both a prepared directory structure and pre-populated example data for GENTANGLE. This data can be used in examples to quickly run the different entry points on GENTANGLE's Singularity container (please see details [here](https://github.com/BiosecSFA/gentangle/wiki/Running-the-pipeline)). It is important to bind the local directory containing the data with a specific directory within the container (see details below). In the examples below in this wiki page, we will assume that you have installed DATANGLE in `/path/datangle` where `/path` is whatever path you may have chosen.

## Getting the DATANGLE repo 

The DATANGLE repo provides the necessary files and directory structure to run the GENTANGLE pipeline. You can download it using git (if you don't have git installed in your system you can download from [the official git website](https://git-scm.com/downloads). To get DATANGLE, you just need to clone the repository:
```git clone https://github.com/BiosecSFA/datangle.git```

__NOTE__: If you are not entangling your own genes of interest and are testing the CAMEOX pipeline with the two genes the original CAMEOS paper presented (infA and aroB), you can use pre-built MSA and trained HMM/MRF models suited for CAMEOX, all available in the DATANGLE repository. You will not need to download the protein database or specify custom input gene sequences. You can generate entanglement proposals using the DATANGLE pre-build and pre-computed CAMEOX required files for this example. (see Getting DATANGLE example files)

## Getting DATANGLE example files on git LFS 

A couple of data files are larger than the size that the standard git repositories are usually able to manage and an extension to git called git-lfs is required. This extension is automatically installed with git in recent versions of git. Depending on the version of git and the git-lfs extension that you have in your system, you may need to run additional commands to download the pre-computed example files for infA and aroB. This step is not required if you are entangling your own genes of interest and have downloaded the protein database and specified custom input gene sequences. 

### Checking that you have the git LFS extension available
Try `git lfs version`. If you get an error, then you will need to install git-lfs using the instructions on [the git lfs installation page](https://github.com/git-lfs/git-lfs?tab=readme-ov-file#installing). Before that, you may want to upgrade your git software to the latest version, that you can download from [the official git website](https://git-scm.com/downloads).

### Install the LFS extension if not already installed
Just run the next git command:
```
git lfs install
```

### Pull the data
In the same directory where you have cloned the DATANGLE repository issue the next command:
```
git lfs pull
```

**IMPORTANT**: If you get an error from GitHub refusing to download the files related to the bandwidth quota of the LFS service, please contact the authors as soon as possible using your preferred method —opening an issue in the repository is a totally valid choice. Contrary to other providers, GitHub charges for the bandwidth of the LFS service even for public/educational/research projects by using data packages. As of April 2024, git LFS receives 1 GiB of free storage and 1 GiB a month of free bandwidth on GitHub. With our LFS files reaching 2/3 of the free quota for the storage, the bandwidth is quickly exhausted when the users clone the repository and pull the files from the GitHub LFS server. It is easy that the free bandwidth (or successive data packages) get exhausted before we can purchase an upgrade. If you find this situation, please reach out to us at your early convenience.

### Check the data
Check the size of the next large data files:
* `/path/datangle/jlds/aroB_pf5_uref100.jld` ~ 451 MB
* `/path/datangle/jlds/infA_pf5_uref100.jld` ~ 17.5 MB
* `/path/datangle/msas/aroB_pf5_uref100.sto` ~ 203 MB
