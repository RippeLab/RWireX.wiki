We'll use the [test data](https://github.com/RippeLab/RWireX/wiki/Test-data) to compute metacell co-accessibility.
<br />
<br />

## Generate tile accessibility matrix
For now, we generate the tile accessibility matrix only for chromosome 6 to reduce run time and required resources. We selected 10 kb for tile sizes, but this can be adapted considering data quality and resolution requirements.

```r
### Exclude all chromosomes, except chromosome 6
excludeChr <- getSeqnames(proj)
excludeChr <- c(excludeChr, "chrM", "chrY")
excludeChr <- excludeChr[excludeChr != "chr6"]

### Generate tile accessibility matrix without binarizing the counts
proj <- addTileMatrix(proj, tileSize = 10000, binarize = FALSE, 
                      excludeChr = excludeChr, force = TRUE)
```
<br /> 

## Compute metacell co-accessibility
Next, we compute metacell co-accessibility across all samples. If you use your own data, you might want to consider selecting multiple cell clusters or cell types for combined analysis.

```r
### Get samples
samples <- unique(proj$Sample)

### Define number of cells per metacell
numCellsPerMetacell <- 10

### Define number of metacells
totalCells <- nrow(proj@cellColData)
numMetacells <- 0.9 * totalCells / numCellsPerMetacell

### Run co-accessibility analysis
mcCoacc <- RWireX::getCoAccessibility(proj, 
                                      useMatrix = "TileMatrix", 
                                      binaryMatrix = FALSE,
                                      maxDist = 2e+06, 
                                      AggregationMethod = "unique",
                                      numCellsPerAggregate = numCellsPerMetacell,
                                      numAggregates = numMetacells, 
                                      log2Norm = FALSE, 
                                      returnLoops = TRUE)
```
<br /> 

## Call contiguous domains of enriched co-accessibility (DCs)
From the metacell co-accessibility, we can identify domains of contiguously enriched co-accessibility. This will take a few minutes to run.

```r
DCs <- RWireX::getCoAccessibleDomains(mcCoacc)
```
<br /> 

Have a look at the called DCs.

```r
DCs
```
```r
GRanges object with 238 ranges and 2 metadata columns:
        seqnames              ranges strand |     Level coaccessibility_score
           <Rle>           <IRanges>  <Rle> | <numeric>             <numeric>
    [1]     chr6        80000-109999      * |         1              1.000000
    [2]     chr6       120000-249999      * |         1              0.100315
    [3]     chr6       390000-449999      * |         1              0.208128
    [4]     chr6       440000-519999      * |         1              0.101113
    [5]     chr6     1210000-1309999      * |         1              0.137951
    ...      ...                 ...    ... .       ...                   ...
  [234]     chr6   54380000-54699999      * |         3             0.0456990
  [235]     chr6   68900000-69179999      * |         3             0.0427690
  [236]     chr6 125910000-126219999      * |         3             0.0451349
  [237]     chr6 150320000-151009999      * |         3             0.0686703
  [238]     chr6 168010000-168289999      * |         3             0.1435719
  -------
  seqinfo: 1 sequence from an unspecified genome; no seqlengths
```
<br /> 

## Visualize DCs by co-accessibility map
We can visualize DCs by heatmap. The heatmap color reflects the correlation coefficient from metacell co-accessibility. DCs called from metacell co-accessibility are annotated. Here, we selected an exemplary region on chromosome 6 from our preprint.

```{r}
DC_example <- as("chr6:137100000-138100000", "GRanges")

plotCoAccessibilityMap(CoAccessibility = mcCoacc,
                       region = DC_example,
                       annotation = list(DCs = DCs),
                       onlyPos = FALSE, rescale = FALSE)
```
<img src="https://github.com/RippeLab/RWireX/blob/master/figures/05_DCmap.jpeg" width="600">
<br /> 

```{r}
pdf("CoAccessibilityMap.pdf"), width = 21, height = 15)
plotCoAccessibilityMap(CoAccessibility = mcCoacc,
                       region = DC_example,
                       annotation = list(DCs = DCs),
                       onlyPos = FALSE, rescale = FALSE)
dev.off()
```