Once we have performed a Bilby and Bayeswave analysis, we can now post-process the data. 

### Generating summary pages

The first step is to create [summarypages](https://lscsoft.docs.ligo.org/pesummary/stable_docs/core/cli/summarypages.html) of the Bilby run. Inside of the `PHENOM_dCS_ELL_SNR` directory, do

```
summarypages --webdir summary_pages --samples outdir_fref/fast_tutorial_result.json --labels summary_pages -c ../Files/fake_config.ini --disable_interactive --disable_corner --disable_expert -multi_process 1 --no_ligo_skymap --disable_remnant --delta_f 0.00048828125 --f_final 2048 --f_low 25 --f_ref 30 --disable_prior_sampling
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

In order to generate whitened Bilby and Bayeswave waveform reconstructions on CIT, do



### Generating plots



