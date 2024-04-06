# Required data for running GENTANGLE

The prerequisites for running the GENTANGLE pipeline from scratch for a gene pair are:
1. DATANGLE (recommended)
2. A protein database for homologous search (unless the user provides their own alignments).
3. Custom input gene sequences (both amino acids and nucleotides sequences in fasta format)
4. Parameters for the entanglement (can be easily adapted from the example on DATANGLE)

## DATANGLE

While this is not technically a requirement, we strongly recommend to clone the DATANGLE repo as it provides:
1. A fully compatible data directory structure with GENTANGLE,
2. Example files with GENTANGLE inputs, which are very useful as templates for different gene pairs or parameters,
3. Example files with GENTANGLE output that are useful to learn in advance about the typical results.
3. All the intermediate files to be able to independently test any step of the GENTANGLE pipeline with the Singularity container and using the example entanglement of infA and aroB (these two genes are entangled in [the original CAMEOS paper](https://www.science.org/doi/full/10.1126/science.aav5477)).

Please see details on the [[DATANGLE|DATANGLE]] wiki page.

## Protein database 

### Do I need to download the database?

A protein database is required for finding sequences homologous to your genes of interest in order to build the protein multiple sequence alignments required by CAMEOX. However, if you already have MSAs for the genes to entangle or are testing the pipeline using our provided examples, you can skip this download.

The GENTANGLE container provides an app (the first step of the pipeline) to create MSAs from scratch using an updated local protein database version (a UniProt's UniRef database recommended), which enables local generation of alignments. While we support and recommend this approach, the user is free to generate MSAs using any other procedure and then skip that step of the pipeline. If you are entangling your own genes and don't have pre-built alignments for them, you'll need to download a protein database, so please proceed to the next subsection.

### Getting the protein database

You will need a protein database in fasta format. We recommend that you download [Uniprot's UniRef100 or UniRef90 databases](https://www.uniprot.org/help/uniref) and place it/them at the `/path/datangle/dbs` directory. They are large databases so you will need some free space for them as indicated in the requirements: `uniref90.fasta` for example is 86 GB as of April 2024. The databases can be download from [here](https://www.uniprot.org/help/downloads).

For cases where the target genes are expected to have fewer orthologs we suggest using UniRef100 and for more commonly sequenced genes UniRef90. If there is doubt we suggest starting with the UniRef100, understanding that there may be some sequence redundancy in the retrieved sequences. The sequence redundancy can be managed using the included `ppmsa` app of the GENTANGLE container for curating the multiple sequence alignments with the `--seqid_filter` option to further remove redundant sequences (see more details in [[the step 2 of the pipeline|Running-the-pipeline#per-individual-gene-to-be-entangled]]).

You may use different protein databases in fasta format. Despite the size, we recommend using UniProt's UniRef for its good coverage of a variety of proteins, but some users may prefer to use local metagenomic databases, which are even larger than the recommended ones, but may potentially provide a larger training set.

## Custom input gene sequences 

In order to specify the two gene you'd like to entangle using CAMEOX, you need to create the fasta files containing their protein sequences. In our example, `gene1` is named `infA_pf5_uref100`. 

```
mkdir /path/datatangle/msas/gene1/
mv gene1.refseq.fa /path/datatangle/msas/gene1/
```

`gene1.refseq.fa` is a standard fasta file containing the protein sequence of gene1, with header `>gene1`

You will specify the second gene with the same procedure. You can replace gene1 with any unique name of your gene, but they need to be consistent in the path, filename and fasta header. 

Once the custom input genes are setup you can then follow steps outlined the [end-to-end](https://github.com/BiosecSFA/gentangle/wiki/Running-the-pipeline#per-individual-gene-to-be-entangled) example to build the multiple sequence alignment, which are steps 1 and 2; build the protein fitness models, which are steps 3 and 4; and then organize the various files (such as the jld) files in step 5.  Once steps 1-5 are complete, the entanglement search is run as step 6 and evaluation of output is done in steps 7 and 8.