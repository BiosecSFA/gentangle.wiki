# Running the pipeline via the Singularity container

## Overview

Singularity is a software used to bring containers and reproducibility to scientific computing and the high performance computing (HPC) world. Another common software used for containerization is Docker. We created a container image with all software tools used in this pipeline pre-installed. The software tools can be run either as apps using the commands in this tutorial, or interactively from a container created from the singularity image.  

## Requirements

### Singularity software
The GENTANGLE Singularity container encapsulates all the many required dependencies. Of course, you still need [Singularity](https://sylabs.io/singularity/) software to be able to run the container in your machine. Singularity is usually installed on HPC systems, but an administrator may install it from [source](https://docs.sylabs.io/guides/latest/admin-guide/admin_quickstart.html#installation-from-source) or from [RPM/DEB packages](https://docs.sylabs.io/guides/latest/admin-guide/admin_quickstart.html#installation-from-rpm-deb-packages). Additional methods are detailed in the [installation section of the Admin Guide](https://docs.sylabs.io/guides/latest/admin-guide/installation.html) and quick installation in the [quick installation steps of the User Guide](https://docs.sylabs.io/guides/3.11/user-guide/quick_start.html#quick-installation-steps). For running the GENTANGLE Singularity container, we recommend a recent Singularity version, at least 3.11. 

### Singularity image download

You can download the image in two different versions:
* Default/CPU-only (~1.5GB), from either:
    * Sylabs public Singularity Cloud Library at [https://cloud.sylabs.io/library/khyox/gentangle/gentangle.sif] (https://cloud.sylabs.io/library/khyox/gentangle/gentangle.sif). The container should be accessible with the following command: 
      ```
      singularity pull gentangle.sif library://khyox/gentangle/gentangle.sif
      ```
    * LLNL ftp server at [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle.sif) using your preferred software supporting anonymous ftp download.
* GPU-enabled (~15GB), from LLNL ftp server at [ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle_gpu.sif](ftp://gdo-bioinformatics.ucllnl.org/gentangle/gentangle_gpu.sif) using your preferred software supporting anonymous ftp download.

The GPU-enabled version has been built with explicit support for Nvidia/CUDA GPU platforms. While the training of MRF models can be done with just CPUs, it can be substantially accelerated when using a GPU. Please see below details about how to accomplish this in the **mrftrain** step of [[End-to-end example|Running-the-pipeline#End-to-end-example-for-an-entanglement]].

### Singularity image inspection (optional)

You may inspect the metadata of the container with the next command:
```
singularity inspect gentangle.sif
```
Container version should be 1.0.0 or higher and build date April 2024 or later.

### Singularity image verification (optional)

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

## Working with the different apps

### Overview

The different apps are different points of entry into the container that follow the SCIF standard. You can list the apps with the following command:
```
singularity inspect --list-apps gentangle.sif
```

And you may get a list of apps in alphabetical order similar to the next one, depending on your version of the container:

* **analysis** - Collate output from CAMEOX run and generate ranked candidate solutions and interactive visualization of solutions.
* **cameox** – Run CAMEOX, using HMM and MRF optimization to generate entangled variants of a gene pair.
* ccmpred - Auxiliary entry point to CCMpred software (not intended to be used directly as part of the pipeline, use mftrain instead). 
* hhsuite - Auxiliary entry point to HH-suite software (not intended to be used directly as part of the pipeline, use ppmsa instead).
* **hmmer** – Generate initial alignments with target protein searched against a protein database such as UniRef100 using HMMER suite.
* **hmmtrain** – Train hidden Markov protein models (HMMs) for initial seed sequences to be refined by MRF model.
* julia –  Auxiliary entry point to Julia framework (not intended to be used directly as part of the pipeline).
* **mrftrain** – Train Markov random field (MRF) protein fitness model.
* **outparser** – Parse results from the output dataset of CAMEOX runs.
* **ppmsa** – Generate curated multiple sequence alignment for designated protein from initial alignment obtained with hhmer app.
* python – Auxiliary entry point to Python framework (not intended to be used directly as part of the pipeline).
* **summarize** – Retrieve the scoring parameters from training models to be used in downstream CAMEOX runs.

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
    Example: singularity run --cleanenv --app outparser --mount type=bind,source=/home/user/datangle,dst=/scif/data/cameox gentangle.sif saRGGj2F aroB_pf5_uref90 infA_pf5_uref90 p1
```

### Binding the data directory

It is essential to connect the local directory with input data (and outputs later), such as DATANGLE, to a specific directory inside the container. The bind is done with the next arguments in the singularity command line: `--mount type=bind,source=/path/datangle,dst=/scif/data/cameox`. Alternatively, if you do not have a path containing ':', you can use the next syntax instead of the `--mount` option: `--bind /path/datangle:/scif/data/cameox`. This alternative syntax may be the only choice to set this in the command line if you are using an older version of Singularity. 


## End-to-end example for an entanglement

__The eight steps detailed below correspond to eight different container apps__ (entry points to the container using the Scientific Filesystem standard), with names highlighted in bold. These steps match the enumerated in the paper's Figure 1A (top subfigure). We provide examples for each one of the steps using data in DATANGLE for a infA⥂aroB entanglement, but the user can easily use the examples as a template for their own gene pair.

0. **Preparatory step**: A "step 0" is needed to provide some required input data for the pipeline (please see [[input wiki page|input]] for further details):
    * Some files required by CAMEOX (this is already provided with DATANGLE): parameters for the runs and the sequences of the proteins in fasta format for both amino acids and nucleotides.
    * In the user plans to generate their own alignments from scratch (step 1 of the pipeline), a protein DB in fasta format is required for the search of homologs using HMM models in order to build the MSAs. This can even be a potentially huge DB such as one from metagenomic analysis, but we recommend at least a version of UniProt UniRef DBs. The DB should be placed on `/path/datangle/dbs`; for instance, the path to the UniRef100 DB fasta file would be `/path/datangle/dbs/uniref100.fasta`. We don't provide these DBs as they are large files that are updated often —we recommend to use a current version.

### Per individual gene to be entangled

***

1. **hhmer**: Generation of the initial alignment with jackhmmer (HMMER) for the infA and aroB protein of the _Pseudomonas_ PF5 host based on UniProt's UniRef100 database:
    ```
    singularity run --cleanenv --app hmmer --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100 
    /scif/data/cameox/dbs/uniref100.fasta
    singularity run --cleanenv --app hmmer --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100 
    /scif/data/cameox/dbs/uniref100.fasta
    ```
    The output of this step should contain: 
    ```
    /path/datatangle/msas/infA_pf5_uref100/targets.tblout
    /path/datatangle/msas/infA_pf5_uref100/infA_pf5_uref100.sto
    /path/datatangle/msas/aroB_pf5_uref100/targets.tblout
    /path/datatangle/msas/aroB_pf5_uref100/aroB_pf5_uref100.sto
    ```
    and a number of `.sto` and `.hmm` files generated during the run as results of intermediate iterations. 

***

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
***

3. **hmmtrain**: Train of HMM model with the results of the previous example:
    ```
    singularity run --cleanenv --app hmmtrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
    singularity run --cleanenv --app hmmtrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
    ```
***

4. **mrftrain**: Train of MRF model with the results of the alignment postprocessing step:
    * Using only CPUs (standard Singularity container `gentangle.sif`), with 256 threads:
        ```
        singularity run --cleanenv --env THREADS=256 --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
        singularity run --cleanenv --env THREADS=256 --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
      ```
    * Using GPU acceleration (GPU-enabled Singularity container `gentangle_gpu.sif`):
        * Use defaults:
            ```
            singularity run --cleanenv --nv --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle_gpu.sif infA_pf5_uref100
            singularity run --cleanenv --nv --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle_gpu.sif aroB_pf5_uref100
            ```
        * Set a specific I/O directory, different number of iterations (100 is the default), and a different GPU device (0 is the default):
            ```
            singularity run --cleanenv --nv --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle_gpu.sif infA_pf5_uref100 /scif/data/cameox/msas/infA_pf5_uref100 20 1
            singularity run --cleanenv --nv --app mrftrain --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle_gpu.sif aroB_pf5_uref100 /scif/data/cameox/msas/aroB_pf5_uref100 40 2
            ```
***

5. **summarize**: Pre-CAMEOX summarization step to retrieve the required energies and pseudolikelihoods of the sequences in the alignment, warning this step can take on the order of 35 minutes to run (for each gene):
    ```
    singularity run --cleanenv --app summarize --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif infA_pf5_uref100
    singularity run --cleanenv --app summarize --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100
    ```
***

### Per entanglement (involving the couple of genes to be entangled)

NOTE: The next step assumes that you have run the previous steps for the two genes to be entangled, which are `infA_pf5_uref100` and `aroB_pf5_uref100` in this example that follows [DATANGLE](https://github.com/BiosecSFA/DATANGLE) data.

***

6. **cameox**: CAMEOX run with all the prerequisites ready using the example parameter file `aroB_infA_pf5_uref100_debug.txt` from DATANGLE and 256 threads on a shared-memory node:
    ```
    singularity run --cleanenv --env THREADS=256 --app cameox --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif /scif/data/cameox/paramfiles/aroB_infA_pf5_uref100_debug.txt -n rand -l rand -g -g
    ```

***

7. **outparser**: Post-CAMEOX step to retrieve detailed results for the CAMEOX execution with barcode `3Tgcn6kD` —the barcodes are generated automatically per run in order to avoid overlap in filenames and content. Please replace `3Tgcn6kD` with the barcode of your own CAMEOX run. 
    ```
    singularity run --cleanenv --app outparser --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif 3Tgcn6kD aroB_pf5_uref100 infA_pf5_uref100
    ```
    The automatically generated barcode can be found in:
        1. messages to the console and log output of CAMEOX (`/path/datangle/output/geneLabel1_geneLabel2_p1/log_<barcode>.csv`)
        2. the filename of output and log files such as `/path/datangle/output/geneLabel1_geneLabel2_p1/saved_pop_<barcode>.csv`
        3. the contents of the metadata file `/path/datangle/output/geneLabel1_geneLabel2_p1/CAMEOX_geneLabel1_geneLabel2_metadata.csv`, which contains the metadata for all the runs for the same gene pair and frame.

    Results of this step will be placed in `/path/datangle/output/aroB_pf5_uref100_infA_pf5_uref100_p1` in our example.
    Key output files are `summary_<barcode>.csv` and `variants_<barcode>.fasta`, which contain the model scores for each entanglement design in a csv file and a fasta file with the raw sequences and informative headers. 

    In addition, there are equivalent files for the sequences produced from the first stage of entanglement using just the HMM models, previous to any MRF-based optimization. This allows for the use of your own custom models for refining sequence proposals or study the net trajectory of the variants in the solution space due to the optimization. These additional files are: `sum_hmm_<barcode>.csv` and `vars_hmm_<barcode>.fasta`. This step may take some time depending on the number of variants of the CAMEOX run.

    __IMPORTANT__: You can skip this 7th step if you are interested in the final analysis of all the CAMEOX runs for an entanglement (next/final 8th step), as the analysis code will automatically call this 7th step (outparser) iteratively as needed for all the barcodes corresponding to the CAMEOX runs for the specified entanglement.

***

8. **analysis**: A comprehensive analysis of the CAMEOX run(s) for a given entanglement, including interactive visualization of the proposed and selected sequences, can be automatically generated using the example Jupyter notebook:  
    ```
    singularity run --cleanenv --app analysis --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif aroB_pf5_uref100 infA_pf5_uref100
    ```

    Final results of this step will be placed in `/path/datangle/output/aroB_pf5_uref100_infA_pf5_uref100_p1`:
        * Interactive plots in `iplot_*.html` HTML files viewable with any JavaScript-enabled browser.
        * Selected variants per criterion (see paper for details):
            * Text tables in `*.csv` files with data and metadata,
            * Pandas dataframes serialized and compressed in Binary tables compressed in `*.pkl.bz2` files.

    __NOTE:__ This step will launch the previous app (`outparser`) as needed for all the CAMEOX runs belonging to a gene pair and frame. Depending on the number of runs and the variants per run, this may be time consuming. After that pre-processing step, it will process the resulting dataset containing results from all those runs. This dataset which may potentially range from hundreds to millions of entangled variants, with total processing time ranging from seconds to hours.

    More information on output data is given in the [output](https://github.com/BiosecSFA/gentangle/wiki/output) section and in particular descriptions of the different criteria used to ranked solutions for experimental testing. 

***

### More advanced examples

#### Running parts of the pipeline interactively 

For debugging purposes, or for exploring more fine-grained options of each step from the tutorial above, it might be useful to start a shell within the CAMEOX singularity container image. 

```
singularity shell --mount type=bind,source=/path/datangle,dst=/scif/data/cameox gentangle.sif
```

The bash commands ran at each step are located in `/scif/apps/*/scif/runscript`. You can run all the software tools used in this pipeline directly from the bash shell, such as `jackhmmer`, `hmmbuild`, `ccmpred`, `hhfilt`, `julia`, `python`, `jupyter` and many more. You can also do the same but initiating the shell for a specific app (point of entry to the container) with the `--app [appname]` to have a better environment for a specific program.

#### Using the analysis app of the container to run a customized downstream analysis notebook

One can easily imagine a situation where a user may want to extend or modify the GENTANGLE downstream analysis Jupyter notebook, for instance, to add additional plots or to exclude some sampling methods. There is no need to any local installation of software with the next procedure:
1. Clone the GENTANGLE repository in a local directory, such as `/mypath/gentangle`
2. Copy `/mypath/gentangle/notebooks/Gentangle_downstream.ipynb` to a location that will be bind to the container, such as '/path/datangle/'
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
    papermill --request-save-on-cell-execute --progress-bar -k python3 /scif/data/cameox/Gentangle_downstream.ipynb /scif/data/cameox/output/aroB_pf5_uref100_infA_pf5_uref100_p1/Gentangle_downstream_out.ipynb -p PROTa aroB_pf5_uref100 -p PROT infA_pf5_uref100 -p FRAME p1 -p POP_SIZE_THRESHOLD 500 -p ITERS_THRESHOLD 1 -p NUM_ERP 2 -p SAMPLE_SIZE 250 -p OVERDEN_NUM 3 -p OVERDEN_PEN 0.2 -p OVERDEN_BIN 25
    ```
