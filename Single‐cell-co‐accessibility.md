## Generate peak accessibility matrix
First, we generate the peak accessibility matrix. For now, we subset our peak set to reduce computational time.

```ruby
### Only take peaks on chromosome 8
PeakSet <- PeakSet[seqnames(PeakSet) == "chr8"]

### Add peaks to ArchR project
proj <- addPeakSet(proj, peakSet = PeakSet)

### Generate peak accessibility matrix without binarizing the counts
proj <- addPeakMatrix(proj, binarize = FALSE)
```

## Compute single-cell co-accessibiltiy
<br />
Now, we compute single-cell co-accessibility for each sample separately as our samples consist of homogeneous cells (sampe TNFa treatment timepoint, all G1 cell cycle phase). If you use your own data, you might want to consider selecting homogeneous cell clusters of cell types.

```ruby
singlecell_coaccessibility_list <- list()

for (sample in samples){
    cells <- rownames(proj@cellColData)[proj$Sample == sample];
    singlecell_coaccessibility_list[[sample]] <- RWireX::getCoAccessibility(proj, 
                                                                            useMatrix = "PeakMatrix",
                                                                            cellsToUse = cells,
                                                                            maxDist = 1e+06, 
                                                                            AggregationMethod = "single_cell_resolution",
                                                                            log2Norm = FALSE,
                                                                            returnLoops = TRUE)
}
```
<br />
As a sanity check, we can have a look at the number of co-accessible links computed per sample. These should be exactly the same for all samples.

```ruby
lapply(singlecell_coaccessibility_list, function(x){length(x$CoAccessibility)})
$HUVEC_TNFa_0min_Rep    1838222
$HUVEC_TNFa_30min_Rep    1838222
$HUVEC_TNFa_240min_Rep    1838222
```

## Compute background co-accessibility
We want to assess, which of these co-accessible links are true-positive. 

```ruby
background_coaccessibility_list <- list()

for (sample in samples){
    cells <- rownames(proj@cellColData)[proj$Sample == sample];
    background_coaccessibility_list[[sample]] <- RWireX::getBackgroundCoAccessibility(proj, 
                                                                            useMatrix = "PeakMatrix",
                                                                            cellsToUse = cells,
                                                                            maxDist = 1e+06, 
                                                                            AggregationMethod = "single_cell_resolution",
                                                                            log2Norm = FALSE)
}
```

## Filter autonomous links of enriched co-accessibility (ACs)
