# Lab 01: Tour of ISAAC-NG

## Check the raw data

All raw data will be located in `/lustre/isaac/proj/UTK0298/data/raw`.

To confirm, run:

```
ls /lustre/isaac/proj/UTK0298/data/raw
```

❓ You should see a metadata.txt file and 12 gzipped fastq files. Does that mean we have 12 samples?

<details>
  <summary>Answer</summary>
  
  Because these are paired-end reads, there are 6 samples.
  (3 replicates x 2 timepoints)

</details>

You can also see our reference files from NCBI.

```
ls -lh /lustre/isaac/proj/UTK0298/data/reference
```

Of note are the following files:
- GCA_000001735.2_TAIR10.1_genomic.fna (our reference genome)
- genomic_modified.gff (our annotation file)
- protein.faa (protein coding sequences extracted from our fasta file)
- cds_from_genomic.fna (CDS sequences extracted from the fasta file)


## Set up analysis directory

```
cd /lustre/isaac/proj/UTK0298/analysis
```

```
mkdir <your_username>
cd <your_username>
```

```
mkdir 01_tour
```

Now create a shell script called `salloc.sh` with the following content:
```
#!/bin/bash

salloc --account isaac-utk0298 \
       --partition=short \
       --qos=short \
       --nodes=1 \
       --ntasks=10 \
       --mem=5G \
       --time=0-03:00:00
```
