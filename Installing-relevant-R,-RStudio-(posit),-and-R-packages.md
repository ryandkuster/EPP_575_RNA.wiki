# Before performing RNA-Seq exercises, you'll need the following software and packages on your device

## Get base R
https://mirrors.nics.utk.edu/cran/

## Install RStudio Desktop (posit) from this link
https://posit.co/downloads/

## From an interactive R session or RStudio, install the following packages

```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
BiocManager::install("tximport")
BiocManager::install("GenomicFeatures")
BiocManager::install("clusterProfiler")
BiocManager::install("pathview")
BiocManager::install("enrichplot")

install.packages("tidyverse")
install.packages("pheatmap")
```

It is recommended to check that these installs work by attempting to load each package using library(), for example:
```
library(DESeq2)
```