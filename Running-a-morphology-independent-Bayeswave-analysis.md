### Setting up Bayeswave

The instructions for installing Bayeswave can be found [here](https://git.ligo.org/lscsoft/bayeswave/blob/master/doc/install.md#install-everything). 

Below are CIT-specific instructions for setting up a conda environment to run Bayeswave. First, grab the source code using

```
export BAYESWAVE_REPO=${HOME}/src/lscsoft/bayeswave
export BAYESWAVE_PREFIX=${HOME}/opt/lscsoft/bayeswave
git clone https://git.ligo.org/lscsoft/bayeswave.git ${BAYESWAVE_REPO}
```

Next, set up a conda environment using the `environment.yaml` file.

First, change the python version in the file from `"python"` to `"python=3.7"` ([instructions](https://stackoverflow.com/questions/64670318/how-to-create-a-new-conda-env-based-on-a-yml-file-but-with-different-python-vers))

Then use the `environment.yaml` to create a conda environment 

```
## Change python -> python=3.7 in the yaml file
conda env create -f /home/albert.einstein/src/lscsoft/bayeswave/environment.yaml
conda activate bayeswave
```

where `albert.einstein` is your LSC username.

Next, install Bayeswave using an older version of setup tools

```
cd $BAYESWAVE_REPO
pip install setuptools==57
./install.sh ${BAYESWAVE_PREFIX}
cd ${BAYESWAVE_REPO}/BayesWaveUtils
python setup.py install --prefix ${BAYESWAVE_PREFIX}
```

To activate Bayeswave, run 

```
conda deactivate
conda activate bayeswave
source /home/albert.einstein/opt/lscsoft/bayeswave/etc/bayeswave-user-env.sh
```

### Running Bayeswave on beyond-GR injections

Now that we have generated the frames files for a given ell and snr in 

```
BilbyBayeswaveAnalysis/dCS_ELL_SNR
```

we can run a Bayeswave morphology-independent analysis. First, go to the directory `BilbyBayeswaveAnalysis/dCS_ELL_SNR/Bayeswave`. Here, you will see files

```
dCS.ini # the configuration file for the analysis
H1_Cache.lcf, L1_Cache.lcf, V1_Cache.lcf # files pointing to the frames files in the .lcf format Bayeswave requires
run_bw.sh # script to execute Bayeswave
```

In `dCS.ini`, you can modify parameters for Bayeswave, including the number of chains
`run_bw.sh` will use `bayeswave_pipe` to run Bayeswave. If you use the `--condor_submit` argument, this will submit a job on CIT. 

If you wish to run Bayeswave on the command line of a debug node(for testing / debugging), you can do 

```
chmod +x run_bw.sh
./run_bw.sh
```

