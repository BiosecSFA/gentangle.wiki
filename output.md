# Understanding GENTANGLE output

Reported solutions are given in the outputs subdirectory where a subdirectory is created in the form of `{$geneLabel1}_{$geneLabel2}` where `$geneLabel1` and `$geneLabel2` are the gene entanglement pairs. Typically, the gene labels contain info about the reference sequence strain and the (UniRef) database used to build the MSAs. Output is generated running the `analysis` app in the Singularity container.

All solutions are given in the file `summary_{$RUN_ID}.csv` where RUN_ID is a unique pipeline generated identifier for the instance of the pipeline run to generate entanglement pairs.

It is recommended to generate as exhaustive a search as possible to find the best performing solution.  Many more candidate solutions will be proposed than can be experimentally tested. To downselect for solutions to test, four sampling strategies are included:

1) Pareto frontier - select top N solutions along the pareto frontier alternating between the best gene1 and gene2 scores. This sampling strategy samples strictly from the best scoring solutions and should work well with accurate fitness models.

Output file format: `pareto_{$OVERLAP_POSITION}_CAMEOX_{$gene1}_{$db1}_{$gene2}_${db2}_pairs.csv`

2) Multiplicity - select top N solutions by the number of times the solution was found after repeated runs of the pipeline. This gives a secondary sampling strategy to following the Pareto frontier by finding the solutions the pipeline most frequently converges on.

Output file format: `multy_{$OVERLAP_POSITION}\_CAMEOX\_{$gene1}\_{$db1}\_{$gene2}\_{$db2}\_pairs.csv`

3) Overdensity - Estimates the distribution of scores for solutions and creates bins to sample evenly from across the top N most common scoring bins.  The purpose of this sampling option is to use in an early "discovery" phase where there may be less confidence in the model scores and it is useful to collect a set of samples predictive to have a range of fitness values. 

Output file format: `overden_{$OVERLAP_POSITION}\_CAMEOX\_{$gene1}\_{$db1}\_{$gene2}\_${db2}\_pairs.csv`

4) Random - Random sampling across the solution space. Similar to option 3, this can be used in an early "discovery" phase where there is a need to sample widely from the solution space irrespective of the exact model score.  

Output file format: `random_{$OVERLAP_POSITION}\_CAMEOX\_{$gene1}\_{$db1}\_{$gene2}\_${db2}\_pairs.csv`


`OVERLAP_POSITION` refers to the position in the larger gene that the smaller gene is overlayed.  The value is given as a fraction of the larger gene's length.  For example, for a gene embedded in a 1000 nucleotide length gene at position 10 would be represented as ERP01 (Entanglement relative position 1%).

As general guidance, where there is more confidence in the protein fitness models, more reliance should be given to the individual fitness scores and the Pareto frontier sampling strategy should be used.  At an early development stage, it may be useful to rely less heavily on the fitness model score and include some random sampling, which can be used to collect additional data to further train the models.  All four sampling options are provided to allow the user to experiment with different combinations of sampling strategies.

The interactive graphical representation of the output is shown in the link below, this html file is generated as part of the output to manually examine individual solutions.
Double click on each type of sampling strategy to see what candidate solutions are selected.  The options are:
```
pareto\_{$OVERLAP_POSITION}
multy\_{$OVERLAP_POSITION}
overden\_{$OVERLAP_POSITION}
random\_{$OVERLAP_POSITION}
```

Try selecting the Pareto option for the two different `OVERLAP_POSITION` values to see how the model favors one entanglement position over the the other.

[Example Interactive Output](https://biosecsfa.github.io/gentangle/iplot_aroB_pf5_uref100_infA_pf5_uref100_sampled_vars_paper.html)

Note, the final solutions are automatically placed in the csv files in the output directory.

In addition to the csv files there are additional data files storing scores, parameters and statistics, which can be used to better understand patterns in the proposed solution sets.  These files can be evaluated using the provided example [notebook](https://github.com/BiosecSFA/gentangle/blob/main/notebooks/Gentangle_downstream.ipynb)

