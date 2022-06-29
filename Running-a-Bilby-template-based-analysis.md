### Setting up Bilby

Instructions for installing and running Bilby can be found [here](https://lscsoft.docs.ligo.org/bilby/installation.html). 

On CIT, Bilby is already available in the `igwn-py38` conda environment, so you can run

```
conda deactivate
source /cvmfs/oasis.opensciencegrid.org/ligo/sw/conda/etc/profile.d/conda.sh
conda activate igwn-py38
```

### Running Bilby on beyond-GR injections

Now that we have generated the frames files for a given ell and snr in 

```
BilbyBayeswaveAnalysis/dCS_ELL_SNR
```

we can run a Bilby template-based analysis. First, go to the directory `BilbyBayeswaveAnalysis/dCS_ELL_SNR`. Here, you will see files

```
parameters.json # parameters of the injection (metadata for you)
Frames.py # the main Bilby script
Frame.prior # priors for Bilby parameter estimation
run_bilby.sh # script to run the Frames.py Bilby analysis
run_bilby.sub # CIT submission script
run_bilby.dag # dagman submission script - useful for CIT

```

Within `Frames.py`, you can modify which *waveform approximant* you would like to use, as well as the parameters of the Bilby sampler. 
Within `Frame.prior`, you can modify the priors Bilby will use for various parameters.

To run the actual analysis on CIT, modify `run_bilby.sh` to include the environment you would like, `run_bilby.sub` for your accounting group and memory requirements, change the paths in `run_bilby.sh`, `run_bilby.sub`, and `run_bilby.dag` to point to your `BeyondGRAnalysis` repository, and submit with 

```
condor_submit_dag run_bilby.dag
```

If you are not running on CIT, then use a wrapper file for your job scheduler to execute the `Frames.py` script. 

The analysis will produce a directory
```
outdir_fref
```
which will include all of the Bilby output. 
