# Setup

Before you begin, you should already have the R packages installed, but if not please follow the install guide for the relevant packages [here](https://github.com/ryandkuster/EPP_575_RNA/wiki/Installing-relevant-R%2C-RStudio-%28posit%29%2C-and-R-packages).

The R script for this lab can be found at [this link](https://github.com/ryandkuster/EPP_575_RNA/tree/main/data/R_materials), and you should already have it download from our previous exercises.

If you don't already have the github data downloaded:

```
git clone https://github.com/ryandkuster/EPP_575_RNA.git
```

You'll need your count file from the featureCounts step. Use `scp` to copy it to your device:

```
scp /lustre/isaac/proj/UTK0298/analysis/<your_netid>/05_count/combined.counts.txt .
```

You'll need to provide the path to this file in the R script.


