# Required data for running GENTANGLE

## DATANGLE

We recommend to clone the DATANGLE repo as it provides:
1. A fully compatible directory structure with GENTANGLE,
2. Example files with GENTANGLE inputs and outputs,
3. All the intermediate files to be able to independently test any step of the GENTANGLE pipeline with the Singularity container and using the example entanglement of infA and aroB (these two genes are entangled in [the original CAMEOS paper](https://www.science.org/doi/full/10.1126/science.aav5477)).

Please see details on the [[DATANGLE|DATANGLE]] wiki page.

## Getting the protein database

A protein database is required for finding sequences homologous to your genes of interest in order to build the protein multiple sequence alignments required by CAMEOX. If you are entangling your own genes and not testing the pipeline using our provided examples, you will need to download [Uniprot's UniRef100 or UniRef90 databases](https://www.uniprot.org/help/uniref) and place it/them at the `/path/datangle/dbs` directory. They are huge databases so you will need some free space for them as indicated in the requirements: `uniref90.fasta` for example is 86 GB as of April 2024. The databases can be download from [here](https://www.uniprot.org/help/downloads).

For cases where the target genes are expected to have fewer orthologs we suggest using UniRef100 and for more commonly sequenced genes UniRef90. If there is doubt we suggest starting with the UniRef100, understanding that there may be some sequence redundancy in the retrieved sequences. The sequence redundancy can be managed using the included `ppmsa` app of the GENTANGLE container for curating the multiple sequence alignments with the `--seqid_filter` option to further remove redundant sequences (see more details in [[the step 2 of the pipeline|Running-the-pipeline#per-individual-gene-to-be-entangled]]).

## Custom input gene sequences 

In order to specify the two gene you'd like to entangle using CAMEOX, you need to create the fasta files containing their protein sequences. In our example, `gene1` is named `infA_pf5_uref100`. 

```
mkdir /path/datatangle/msas/gene1/
mv gene1.refseq.fa /path/datatangle/msas/gene1/
```

`gene1.refseq.fa` is a standard fasta file containing the protein sequence of gene1, with header `>gene1`

You will specify the second gene with the same procedure. You can replace gene1 with any unique name of your gene, but they need to be consistent in the path, filename and fasta header. 
