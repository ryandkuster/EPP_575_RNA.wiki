# Lab 01: Tour of ISAAC-NG

```
ssh <your_username>@login.isaac.utk.edu
```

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
       --ntasks=4 \
       --mem=5G \
       --time=0-02:30:00
```

Save it, then run the bash script:
```
bash request_salloc.sh
```

Standard out will display output in the following form:
```
salloc: Pending job allocation 1562131
salloc: job <number> queued and waiting for resources
salloc: job <number> has been allocated resources
salloc: Granted job allocation <number>
salloc: Waiting for resource configuration
salloc: Nodes <nodeid> are ready for job
```

Congratulations, your node is now ready for an interactive session!

To interact with your node:
```
ssh <nodeid>
```

Your shell prompt should no longer read `login1` or `login2`, and should now show your node name. You are also automatically in your home directory, so be sure to change to where you'd like to be.

To leave the shell, simply type the command `exit` and hit enter.