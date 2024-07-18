## Generate tile accessibility matrix
For now, we generate the tile accessibility matrix only for chr6 to reduce run time and required resources. We selected 10 kb for tile sizes, but this can be adapted considering data quality and resolution requirements.

```ruby
### Exclude all chromosomes, except chr6
excludeChr <- getSeqnames(proj)
excludeChr <- c(excludeChr, "chrM", "chrY")
excludeChr <- excludeChr[excludeChr != "chr6"]

### Generate tile accessibility matrix without binarizing the counts
proj <- addTileMatrix(proj, tileSize = 10000, binarize = FALSE, 
                      excludeChr = excludeChr, force = TRUE)
```
<br /> 

## Compute metacell co-accessibility
blablablub

```ruby
### Define number of cells per replicate
numCellsPerAggregate <- 10

### Define number of aggregates
totalCells <- nrow(proj@cellColData)
numAggregates <- 0.9 * totalCells / 10

### Run co-accessibility analysis
mcCoacc <- RWireX::getCoAccessibility(proj, 
                                      useMatrix = "TileMatrix", 
                                      binaryMatrix = FALSE,
                                      maxDist = 2e+06, 
                                      AggregationMethod = "unique",
                                      numCellsPerAggregate = numCellsPerAggregate,
                                      numAggregates = numAggregates, 
                                      log2Norm = FALSE, 
                                      returnLoops = TRUE)
```
<br /> 

## Call contiguous domains of enriched co-accessibility (DCs)
xyz

```ruby
domains <- RWireX::getCoAccessibleDomains(mcCoacc)
```
<br /> 

## Visualize DCs by co-accessibility heatmap