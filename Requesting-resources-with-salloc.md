## Requesting resources using salloc

When learning to use a HPC environment with a resource manager (e.g. slurm), it can be a useful intermediate to run an interactive environment instead of running as a batch job (not interactive).

```
salloc --account isaac-utk0298 \
       --partition=short \
       --qos=short \
       --nodes=1 \
       --ntasks=4 \
       --mem=5G \
       --time=0-02:15:00
```