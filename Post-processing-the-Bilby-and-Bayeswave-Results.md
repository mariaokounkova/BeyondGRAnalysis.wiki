Once we have performed a Bilby and Bayeswave analysis, we can now post-process the data. 

### Generating summary pages

The first step is to create [summarypages](https://lscsoft.docs.ligo.org/pesummary/stable_docs/core/cli/summarypages.html) of the Bilby run. Inside of the `dCS_ELL_SNR` directory, do

```
summarypages --webdir summary_pages --samples outdir/beyondgr_result.json --labels summary_pages -c ../Files/fake_config.ini --disable_interactive --disable_corner --disable_expert -multi_process 1 --no_ligo_skymap --disable_remnant --delta_f 0.00048828125 --f_final 2048 --f_low 25 --f_ref 30 --disable_prior_sampling
```

For a summarypages executable on CIT, you can activate

```
source /cvmfs/oasis.opensciencegrid.org/ligo/sw/conda/etc/profile.d/conda.sh
conda activate igwn-py39-testing
```

This will then create a directory `summary_pages` which will contain parameter posterior distributions, which can be plotted with `BilbyBayeswaveAnalysis.ipynb` to generate corner and kde plots such as

[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/dCSCorner_lohi.png|]]
[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/kde_chi_p_125.png|]]

### Generating waveform reconstructions

In order to generate whitened Bilby and Bayeswave waveform reconstructions, we use the `igwn-wave-compare` code from Sudarshan Ghonge, available [here](https://git.ligo.org/sudarshan-ghonge/igwn-wave-compare). On CIT, this can be accessed using

```
source /home/sudarshan.ghonge/source_iwc.sh
```

First, run the `reclal.py` script to produce waveform reconstructions in the `dCS_ELL_SNR` directory of your choice:

```
reclal.py --li-samples-file summary_pages/samples/summary_pages_pesummary.dat --psd /path/to/BeyondGRAnalysis/BilbyBayeswaveAnalysis/dCS_ELL_SNR/BayesWave/Run/1126259462.000_H1-PSD.dat /path/to/BeyondGRAnalysis/BilbyBayeswaveAnalysis/dCS_ELL_SNR/BayesWave/Run/1126259462.000_L1-PSD.dat /path/toBeyondGRAnalysis/BilbyBayeswaveAnalysis/dCS_ELL_SNR/BayesWave/Run/1126259462.000_V1-PSD.dat --srate 2048.0 --li-epoch 1126259460.0 --trigtime 1126259462.0 --nwaves 200 --approx IMRPhenomXPHMpseudoFourPN --duration 4.0 --output-dir . --make-plots  --flow 25.0 --ifos H1 L1 V1  --fref 30.0 --amp-order 0
```

This will generate a directory `LI_reconstruct` with reconstructed waveforms sampled from the Bilby posterior distributions. In particular, `waveforms_samples.npy` contains waveforms sampled from the posterior, and `*_summary_waveforms_samples.dat` contains maximum likelihood and MAP waveforms and their respective confidence intervals for detector `*`. 

### Computing mismatches and generating plots

All of the analysis including computing mismatches between reconstructed Bayeswave and Bilby waveforms can be found in `BilbyBayeswaveAnalysis.ipynb`, letting you produce plots such as 

[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/Reconstructions.png|]]
[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/Mismatches.png|]]
[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/BWLIMismatch.png|]]

If you would like, the `igwn-wave-compare` code from Sudarshan Ghonge, available [here](https://git.ligo.org/sudarshan-ghonge/igwn-wave-compare) also generates Bilby - Bayeswave comparison plots, which can be called with

```
bw_li_inj.py --bw-dir BayesWave/Run/trigtime_1126259462.000000000_0.0_0.0_0 --li-dir LI_reconstruct --flow 30.0 --fhigh 1024.0 --srate 2048.0 --ifos H1 L1 V1 --trigtime 1126259462.0 --epoch 1126259460.0 --duration 4.0 --output-dir bw_li_output --make-plots --whitened-data
```