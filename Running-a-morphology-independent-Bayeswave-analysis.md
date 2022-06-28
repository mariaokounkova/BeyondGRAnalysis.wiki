Now that we have generated the frames files for a given ell and snr in 

```
BilbyPE/PHENOM_dCS_ELL_SNR
```

we can run a Bayeswave morphology-independent analysis. First, go to the directory `BilbyPE/PHENOM_dCS_ELL_SNR/Bayeswave`. Here, you will see files

```
dCS.ini # the configuration file for the analysis
H1_Cache.lcf, L1_Cache.lcf, V1_Cache.lcf # files pointing to the frames files in the .lcf format Bayeswave requires
run_bw.sh # script to execute Bayeswave
```

In `dCS.ini`, you can modify parameters for Bayeswave, including the number of chains
`run_bw.sh` will use `bayeswave_pipe` to run Bayeswave. If you use the `--condor_submit` argument, this will submit a job on CIT. 

Note that you will need an environment for bayeswave. I have one on CIT with `conda activate bayeswave`. 

### Setting up a conda environment to run Bayeswave

(TODO: modify these instructions)