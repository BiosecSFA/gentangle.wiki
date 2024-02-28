# GENTANGLE

Welcome to the GENTANGLE wiki! 

Here you can find useful links and updated documentation about GENTANGLE (Gene Tuples ArraNGed in overLapping Elements), a high performance containerized pipeline for the computational design of two overlapping genes translated in different reading frames of the genome. GENTANGLE can be used to design and test gene entanglements for microbial engineering projects using arbitrary sets of user specified gene pairs.

Details about the different parts of the pipeline and how to use them to obtain and analyze entangled variants are provided. For licensing information please see the repository.

## DATANGLE 

### Overview

The [DATANGLE](https://github.com/BiosecSFA/DATANGLE) (DATA for genTANGLE) repository contains data for [GENTANGLE](https://github.com/BiosecSFA/gentangle) protein entanglement pipeline. The purpose of DATANGLE is providing both a prepared directory structure and pre-populated example data for GENTANGLE. This data can be used in examples to quickly run the different entry points on GENTANGLE's Singularity container, as shown below in this page. It is important to bind the local directory containing the data with a specific directory within the container (see details below). In the examples below in this wiki page, we will assume that you have installed DATANGLE in `/path/datangle` where `/path` is whatever path you may have chosen.

### Required data for running GENTANGLE

#### Getting DATANGLE repo 

The DATANGLE repo will provide the necessary files and file structures to run the GENTANGLE pipeline. You can download it using git:
```git clone https://github.com/BiosecSFA/datangle.git```


__NOTE__: If you are not entangling your own genes of interest and are testing the CAMEOX pipeline with the two genes the original CAMEOS paper presented (infA and aroB), you can use pre-built MSA and trained HMM/MRF models suited for CAMEOX, all available in the DATANGLE repository. You will not need to download the protein database or specify custom input gene sequences. You can generate entanglement proposals using the DATANGLE pre-build and pre-computed CAMEOX required files for this example. (see Getting DATANGLE example files)

#### Getting the protein database

A protein database is required for finding sequences homologous to your genes of interest in order to build the protein multiple sequence alignments required by CAMEOS. If you are entangling your own genes and not testing the pipeline using our provided examples, you will need to download [Uniprot's UniRef100 or UniRef90 databases](https://www.uniprot.org/help/uniref) and place it/them at the `/path/datangle/dbs` directory. They are huge databases so you will need some free space for them. uniref90.fasta for example is 81G as of Febuary 2024. 

#### Custom input gene sequence 

In order to specify the two gene you'd like to entangle using CAMEOX, you need to create the fasta files containing their protein sequences. In our example, `gene1` is named `infA_pf5_uref100`. 

```
mkdir /path/datatangle/msas/gene1/
mv gene1.refseq.fa /path/datatangle/msas/gene1/
```

`gene1.refseq.fa` is a standard fasta file containing the protein sequence of gene1, with header `>gene1`

You will specify the second gene with the same procedure. You can replace gene1 with any unique name of your gene, but they need to be consistent in the path, filename and fasta header. 

#### Getting DATANGLE example files

Depending on the version of git and the git-lfs extension that you have in your system, you may need to run additional commands to download the pre-computed example files for infA and aroB. This step is not required if you are entangling your own genes of interest and have downloaded the protein database and specified custom input gene sequences. 
```
git lfs install
git lfs pull
```
Check the size of the next large data files:

`/path/datangle/jlds/aroB_pf5_uref100.jld` ~ 451 MB

`/path/datangle/jlds/infA_pf5_uref100.jld` ~ 17.5 MB


## Singularity container

### Overview

Singularity is a software used to bring containers and reproducibility to scientific computing and the high performance computing (HPC) world. Another common software used for containerization is Docker. We created a container image with all software tools used in this pipeline pre-installed. The software tools can be run either as apps using the commands in this tutorial, or interactively from a container created from the singularity image.  

### Requirements

#### Singularity software
The Singularity container encapsulates all the many required dependencies. Of course, you still need [Singularity](https://sylabs.io/singularity/) software to be able to run the container in your machine. Singularity is usually installed on HPC systems, but an administrator may install it from [source](https://docs.sylabs.io/guides/3.11/admin-guide/admin_quickstart.html#installation-from-source) or from [RPM/DEB packages](https://docs.sylabs.io/guides/3.11/admin-guide/admin_quickstart.html#installation-from-rpm-deb-packages). Additional methods are detailed in the [installation section of the Admin Guide](https://docs.sylabs.io/guides/3.11/admin-guide/installation.html) and quick installation in the [quick installation steps of the User Guide](https://docs.sylabs.io/guides/3.11/user-guide/quick_start.html#quick-installation-steps). 

#### Singularity image download

You can download the image (~15GB) from [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif) using your preferred software supporting anonymous ftp download.

#### Singularity image inspection (optional)

You may inspect the metadata of the container with the next command:
```
singularity inspect gentangle.sif
```
Container version should be 0.1.1 or higher and build date September 2023 or later.

#### Singularity image verification (optional)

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

### Working with the different apps

#### Overview

The different apps are different points of entry into the container that follow the SCIF standard. You can list the apps with the following command:
```
singularity inspect --list-apps gentangle.sif
```

And you may get a list of apps similar to the next one, depending on your version of the container:
```
cameox
ccmpred
hhsuite
hmmer
hmmtrain
julia
mrftrain
outparser
ppmsa
python
summarize
```

You can retrieve usage and help information of each one of the apps. For instance, for details about the `outparse` app that parses the output of CAMEOX you can execute the next line:
```
singularity run-help --app outparser gentangle.sif
```

And you should get something like the next output:
```
    Gentangle outparser step (downstream CAMEOX)
    Arguments: <runid> [<mark_gene> [<deg_gene> [<frame> [<fasta> [<CAMEOX_output_path>]]]]]
        with defaults:
            <mark_gene> = aroB_pf5_uref100
            <deg_gene> = infA_pf5_uref100
            <frame> = p1
            <fasta> = all
            <CAMEOX_output_path> = $SCIF_APPDATA_cameox/output
```

#### Binding the data directory

It is essential to connect the local directory with input data (and outputs later), such as DATANGLE, to a specific directory inside the container. The bind is done with the next arguments in the singularity command line: `--mount type=bind,source=/path/datangle,dst=/scif/data/cameox`


#### End-to-end example for an entanglement

The eight example steps detailed below correspond to eight different container apps (entry points to the container using the Scientific Filesystem standard) with names highlighted in bold. These steps match the enumerated in the paper's Figure 1A (top subfigure). 

A preparatory step ("step 0") is needed to provide some required files:
* A fasta version of the UniProt (or format-compatible) DB for the search of homologs using HMM models in order to build the MSAs, to be placed on `/path/datangle/dbs`; for instance, the path to the UniRef100 DB fasta file would be `/path/datangle/dbs/uniref100.fasta`. We don't provided these DBs as they are large files that are updated often —we recommend to use a current version.
* Files required by CAMEOX (this is already provided with DATANGLE): parameters for the runs and the sequences of the proteins in amino acids and nucleotides (see [CAMEOX repo README](https://github.com/BiosecSFA/CAMEOX) for details.

##### Per individual gene to be entangled

1. **hhmer**: Generation of the initial alignment with jackhmmer (HMMER) for the infA and aroB protein of the _Pseudomonas_ PF5 host based on UniProt's UniRef100 database:
```
singularity run --cleanenv --app hmmer --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100 /scif/data/cameox/dbs/uniref100.fasta
singularity run --cleanenv --app hmmer --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100 /scif/data/cameox/dbs/uniref100.fasta
```
The output of this step shoud contain: 
```
/path/datatangle/msas/infA_pf5_uref100/targets.tblout
/path/datatangle/msas/infA_pf5_uref100/infA_pf5_uref100.sto
/path/datatangle/msas/aroB_pf5_uref100/targets.tblout
/path/datatangle/msas/aroB_pf5_uref100/aroB_pf5_uref100.sto
```
and a number of `.sto` and `.hmm` files generated during the run. 

2. **ppmsa**: Postprocessing and curating the MSA based on EVcouplings for the same protein. We show here two examples of this step:

 * No sequence identity filtering in order to have a larger quantity of natural sequences: 
```
singularity run --cleanenv --app ppmsa --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100 /scif/data/cameox/msas/infA_pf5_uref100
singularity run --cleanenv --app ppmsa --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100 /scif/data/cameox/msas/aroB_pf5_uref100
```
 * Filter sequences in the alignment with 95% or more sequence identity to others to reduce possible redundancy:
```
singularity run --cleanenv --app ppmsa --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif --seqid_filter 95 infA_pf5_uref100 /scif/data/cameox/msas/infA_pf5_uref100
singularity run --cleanenv --app ppmsa --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif --seqid_filter 95 aroB_pf5_uref100 /scif/data/cameox/msas/aroB_pf5_uref100
```

3. **hmmtrain**: Train of HMM model with the results of the previous example:
```
singularity run --cleanenv --app hmmtrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
singularity run --cleanenv --app hmmtrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
```

4. **mrftrain**: Train of MRF model with the results of the alignment postprocessing step:
```
singularity run --cleanenv --env THREADS=256 --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
singularity run --cleanenv --env THREADS=256 --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
```

5. **summarize**: Pre-CAMEOX summarization step to retrieve the required energies and pseudolikelihoods of the sequences in the alignment, warning this step can take on the order of 35 minutes to run (for each gene):
```
singularity run --cleanenv --app summarize --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
singularity run --cleanenv --app summarize --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
```

##### Per entanglement (involving the couple of genes to be entangled)

NOTE: The next step assumes that you have run the previous steps for the two genes to be entangled, which are `infA_pf5_uref100` and `aroB_pf5_uref100` in this example that follows [DATANGLE](https://github.com/BiosecSFA/DATANGLE) data.

6. **cameox**: CAMEOX run with all the prerequisites ready using the example parameter file `aroB_infA_pf5_uref100_debug.txt` from DATANGLE and 256 threads on a shared-memory node:
```
singularity run --cleanenv --env THREADS=256 --app cameox --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif /scif/data/cameox/paramfiles/aroB_infA_pf5_uref100_debug.txt -n rand -l rand -g -g
```

7. **outparser**: Post-CAMEOX step to retrieve detailed results for the `3Tgcn6kD`. The barcodes are generated automatically per run in order to avoid overlap in filenames and content. Please replace `3Tgcn6kD` with the barcode of your own run of CAMEOX. The automatically generated barcode can be found in `/path/datangle/output/*/summary_*csv`. Warning: this step can take on the order of 15 minutes to run with default settings:
```
singularity run --cleanenv --app outparser --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif 3Tgcn6kD aroB_pf5_uref100 infA_pf5_uref100
```
Results of this step will be placed in `/path/datangle/output/aroB_pf5_uref100_infA_pf5_uref100_p1`.
Key ouput files are `summary_<barcode>.csv` and `variants_<barcode>.fasta`, which contain the model scores for each entanglement design in a csv file and a fasta file with the raw sequences and informative headers.

In addition, there are equivalent files for the sequences produced from the first stage of entanglement using just the HMM models, previous to any MRF-based optimization. This allows for the use of your own custom models for refining sequence proposals or study the net trajectory of the variants in the solution space due to the optimization. These additional files are: `sum_hmm_<barcode>.csv` and `vars_hmm_<barcode>.fasta`.

__NOTE__: You can skip this 7th step if you are interested in the final analysis of all the CAMEOX runs for an entanglement (next/final 8th step), as the analysis code will automatically call this 7th step (outparser) iteratively as needed for all the barcodes corresponding to the CAMEOX runs for the specified entanglement.

8. **analysis**: A comprehensive analysis of the CAMEOX run(s) for a given entanglement, including interactive visualization of the proposed and selected sequences, can be automatically generated using the example Jupyter notebook:  
```
singularity run --cleanenv --app analysis --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100 infA_pf5_uref100
```

Final results of this step will be placed in `/path/datangle/output/aroB_pf5_uref100_infA_pf5_uref100_p1`:
* Interactive plots in `iplot_*.html` HTML files viewable with any JavaScript-enabled browser.
* Selected variants per criterion (see paper for details):
  * Text tables in `*.csv` files with data and metadata,
  * Pandas dataframes serialized and compressed in Binary tables compressed in `*.pkl.bz2` files.


#### Running parts of the pipeline interactively 

For debugging purposes, or for exploring more fine-grained options of each step from the tutorial above, it might be useful to start a container using the CAMEOX singularity container image. 

```
singularity shell --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif
```

The bash commands ran at each stop is located in `/scif/apps/*/scif/runscript`. You can run all the softward tools used in this pipeline directly from bash, such as `jackhmmer`, `hmmbuild`, `ccmpred`, `evcouplings`, `ppmsa`, `julia`, `jupyter` and many more. 

#### Further examples

##### Using the analysis app of the container to run a customized downstream analysis notebook

One can easily imagine a situation were a user may want to extend or modify the GENTANGLE downstream analysis Jupyter notebook, for instance, to add additional plots or to exclude some sampling methods. There is no need to any local installation of software with the next procedure:
1. Clone the GENTANGLE repository in a local directory, such as `/mypath/gentangle`
3. Copy `/mypath/gentangle/notebooks/Gentangle_downstream.ipynb` to a location that will be bind to the container, such as '/path/datangle/'
```
cp /mypath/gentangle/notebooks/Gentangle_downstream.ipynb /path/datangle/
```
3. Use your preferred editor to modify `/path/datangle/Gentangle_downstream.ipynb`, but please do not modify the name of the variables in the PARAMETERS cell, though you can modify their (default) value.
4. Open a containerized shell within the `analysis` app with: 
```
singularity shell --app analysis --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif
```
5. Process the modified notebook with `papermill` using the same parameters that you would pass to the `analysis` app, for instance:
```
papermill --request-save-on-cell-execute --progress-bar -k python3 /scif/data/cameox/Gentangle_downstream.ipynb /scif/data/cameox/output/aroB_pf5_uref100_infA_pf5_uref100_p1/Gentangle_downstream_out.ipynb -p PROTa aroB_pf5_uref100 -p PROTb infA_pf5_uref100 -p FRAME p1 -p POP_SIZE_THRESHOLD 500 -p ITERS_THRESHOLD 1 -p NUM_ERP 2 -p SAMPLE_SIZE 250 -p OVERDEN_NUM 3 -p OVERDEN_PEN 0.2 -p OVERDEN_BIN 25
```





