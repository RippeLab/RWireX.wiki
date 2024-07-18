## Generate peak accessibility matrix
First, we generate the peak accessibility matrix. For now, we subset our peak set to reduce run time and required resources.

```ruby
### Only take peaks on chromosome 8
PeakSet <- PeakSet[seqnames(PeakSet) == "chr8"]

### Add peaks to ArchR project
proj <- addPeakSet(proj, peakSet = PeakSet)

### Generate peak accessibility matrix without binarizing the counts
proj <- addPeakMatrix(proj, binarize = FALSE)
```
<br />

## Compute single-cell co-accessibility
Now, we compute single-cell co-accessibility for each sample separately as our samples consist of homogeneous cells (sampe TNFa treatment timepoint, all G1 cell cycle phase). If you use your own data, you might want to consider selecting homogeneous cell clusters of cell types.

```ruby
scCoacc_list <- list()

for (sample in samples){
    cells <- rownames(proj@cellColData)[proj$Sample == sample];
    scCoacc_list[[sample]] <- RWireX::getCoAccessibility(proj, 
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
lapply(scCoacc_list, function(x){length(x$CoAccessibility)})
$HUVEC_TNFa_0min_Rep    1838222
$HUVEC_TNFa_30min_Rep    1838222
$HUVEC_TNFa_240min_Rep    1838222
```
<br />

## Compute background co-accessibility
We want to assess, which of these co-accessible links are true-positive. Again, we compute the background co-accessibility for each sample separately.

```ruby
bgCoacc_list <- list()

for (sample in samples){
    cells <- rownames(proj@cellColData)[proj$Sample == sample];
    bgCoacc_list[[sample]] <- RWireX::getBackgroundCoAccessibility(proj, 
                                                                   useMatrix = "PeakMatrix",
                                                                   cellsToUse = cells,
                                                                   maxDist = 1e+06, 
                                                                   AggregationMethod = "single_cell_resolution",
                                                                   log2Norm = FALSE)
}
```
<br />
We can have a look at the distribution of background co-accessibility per sample and select appropriate cutoffs. We recommend using the 99th percentile of background co-accessibility as lower cutoff to filter for true-positive co-accessible links.

```ruby
TODO include plot

````
<br />
Have a look at these 99th percentile cutoffs from background co-accessibility for each sample.

```ruby
lapply(background_coaccessibility_list, function(x){round(x$BackgroundCutoff, 4)})
$HUVEC_TNFa_0min_Rep1    0.0851
$HUVEC_TNFa_30min_Rep1    0.0835
$HUVEC_TNFa_240min_Rep1    0.0842
```
<br />

## Filter autonomous links of enriched co-accessibility (ACs)

```ruby
p <- ggplot() + theme_minimal() + scale_fill_manual(values = sample_palette)
for (sample in samples){
    df <- singlecell_coaccessibility_list[[sample]]$CoAccessibility@elementMetadata
    df$sample <- sample
    
    p <- p + geom_histogram(data = as.data.frame(df),
             aes(x = correlation, fill = sample), alpha = 0.5)
}
```
TODO include plot


```ruby
AC_list <- list()

for (sample in samples){
    AC_list[[sample]] <- RWireX::filterCoAccessibility(coAccessibilityLoops = singlecell_coaccessibility_list[[sample]], 
                                                                  corCutOff = background_coaccessibility_list[[sample]]$BackgroundCutoff, 
                                                                  onlyPos = TRUE,
                                                                  perAccess = 5)
}
```
<br />

Have a look at the number of ACs above background per sample.

```ruby
lapply(AC_list, function(x){length(x$CoAccessibility)})
$HUVEC_TNFa_0min_Rep    10263
$HUVEC_TNFa_30min_Rep    10968
$HUVEC_TNFa_240min_Rep    10865
```
<br />

## Visualize ACs by loops
Here, we selected the exemplary region from our publication.

```ruby
### Specify region that you want to plot
AC_example <- as("chr8:102573784-102880000 ", "GRanges")

### Create a plot with pseudo-bulk browser tracks and AC loops in the region of interest
p <- RWireX::plotBrowserTrack(proj, 
                              region = AC_example,
                              groupBy = "Sample", 
                              normMethod = "nFrags", 
                              loops = lapply(AC_list, function(x){x$CoAccessibility}))

grid.newpage(); grid.draw(p)
```

%TODO include plot
<br />

## Compute AC activities per cell

```ruby
AC_activities <- getLinkActivityMatrix(proj,
                                       AC_list$HUVEC_TNFa_0min_Rep1)
```