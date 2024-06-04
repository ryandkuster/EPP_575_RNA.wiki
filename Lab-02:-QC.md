## Software

[FastQC Website](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

[MultiQC Website](https://multiqc.info/)

## Quality assessment of read files

### Symbolic links

When multiplied by the number of students in the workshop, these files are big, and unnecessarily copying each file will use up too much storage space for our system. Rather than copying files to your directory, create a symbolic link.

Navigate back to `/lustre/isaac/proj/UTK0298/analysis/<your_username>`.

Within this directory, create a sub-directory to hold the first step of our analysis:

```
mkdir 02_fastqc
cd 02_fastqc
```


Now, run the command:

```
ln -s /lustre/isaac/proj/UTK0298/data/raw/*fastq.gz .
```

This creates a symbolic link to the fastq files; rather than creating a hard duplicate, this command creates a different type of file that points to the original file. Use `ls -lh` to see your current directory contents.

## FastQC

FastQC is can be loaded using the `module` command on ISAAC-NG with the following command:

``` 
module load fastqc/0.11.9
```

Test that fastqc loaded properly for you. What message pops up if you just run `fastqc`? How about `fastqc -h`?

To run fastqc on your data, run the following:

```
mkdir fastqc_output
fastqc -o fastqc_output -t 2 Col_0h_rep1_1.fastq.gz Col_0h_rep1_2.fastq.gz
```

This creates an HTML file that is unable to be viewed on Terminal. Using the `scp` command from your own device, copy this file to your personal computer to open the HTML file for viewing. (Hint: you may need to use `pwd` to find the path to your file)

```
scp -r <your_username>@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0298/analysis/<your_username>/02_fastqc/fastqc_output/*html .
```
⚠️ If you're on a mac, you may receive a `no matches found` error, which means you'll need to put an escape character (`\` backslash) before wildcards (`*` asterisk) for the command to work.

## Challenge

We have performed quality assessment on a pair of read files for sample Col_0h_rep1. **Repeat this for another pair of files.**

## MultiQC

Once you have both FastQC html files, we can run MultiQC to aggregate our results. Load it with the following commands:

```
module load anaconda3/2023.09
conda activate /lustre/isaac/proj/UTK0298/conda/multiqc
```

In the same directory you ran FastQC, run the following command:

```
multiqc ./fastqc_output
```

What is the importance of the `.` in this command?

Once it has finished running, you will have a file in your `01_fastqc` directory named `multiqc_report.html`. This is the default file name of every run of MultiQC. If time permits, `scp` the multiqc report to your desktop and open it up.

