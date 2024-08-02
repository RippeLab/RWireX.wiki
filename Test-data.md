### Load packages

```r
library(ArchR)
library(SpectralTAD)
library(plotgardener)
library(RWireX)
```
<br />

### We will need to set up our R session to use ArchR.

```r
addArchRThreads(threads = 16) 
addArchRGenome("hg38")
```
<br />

### Download test data

```r
data_paths <- downloadVignetteData()
```
<br />

### Import test data

```r
proj <- loadArchRProject(data_paths$proj)
peaks <- readRDS(data_paths$peaks)
```
```r
proj <- loadArchRProject(data_paths$proj)
peaks <- readRDS(data_paths$peaks)
```
```r
peaks
```