Load packages

```ruby
library(ArchR)
library(SpectralTAD)
library(plotgardener)
library(RWireX)
```
<br />

We will need to set up our R session to use ArchR.

```ruby
addArchRThreads(threads = 16) 
addArchRGenome("hg38")
```
<br />

Load exemplary data
```ruby
PeakSet <- loadRDS("data/PeakSet.rda")
proj <- load("Exemplary_ArchR_Project/Save-ArchR-Project.rds")
```