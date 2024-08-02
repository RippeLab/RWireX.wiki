Installation of RWireX requires R (>= 4.1). 
<br />
<br />
Additionally, it depends on the following packages:
> * ArchR (>= 1.0.1)
> * SpectralTAD (>= 1.16.1)
> * plotgardener (>= 1.6.2)
<br />
<br />
```r
install.packages("devtools")
install.packages("BiocManager")
```
```r
BiocManager::install("plotgardener") # only required for plotCoAccessibilityMap functionality
```
```r
devtools::install_github("GreenleafLab/ArchR", repos = BiocManager::repositories())
ArchR::installExtraPackages()
```
```r
devtools::install_github("dozmorovlab/SpectralTAD")
```
<br />
<br />



Finally, you can install RWireX:
```r
devtools::install_github("RippeLab/RWireX")
```