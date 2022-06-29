### Generating SXS-format Waveforms

The first step to replicate this research is to generate beyond-GR waveforms with various coupling parameters. This involves combining a GR waveform with the corresponding leading-order beyond-GR correction, of the form 

```
total_strain = gr_strain + elll^4 beyond_gr_strain_correction
```

where `ell` is the coupling parameter for the theory. The `gr_strain` and `beyond_gr_strain_correction` waveforms live in the directory `Waveforms/Lev*`, where `*` corresponds to the resolution of the numerical relativity simulation (for best results, use `Lev5`). `BackgroundStrain.h5` corresponds to the background GR strain, and `DeltaStrain.h5` corresponds to the beyond-GR strain correction. 

In order to generate the full beyond-GR waveform, run (in the root directory)

```
python3 Generate_dCS_Strain.py --ell Ell --lev LEV 
```

where `ELL < 1` is the value of the dimensionless coupling constant that you would like, and `LEV` is the numerical relativity simulation resolution you would like to use. Additional arguments can be seen with `python3 Generate_dCS_Strain.py`. In terms of the version of `python`, on CIT I use `conda activate igwn-py37`

This will generate files in `Waveforms/Lev*` of the form `dCS_Strain_**.h5` where `*` is the value of `LEV` and `**` is the value of the coupling constant with `.` replaced with `p` (so for example `ell = 0.3` will give `0p3`). These files are in the SXS waveform format, and can be used for a variety of other analyses. 

### Generating Frames Files

Now that we have the waveforms, let's generate frames files for our injected data. This happens in the notebook `GenerateFramesFiles.ipynb` using the method `CreateFramesFiles` (there is an example in the notebook), where you specify injection parameters and an SNR. Before you do this, modify the file `BilbyBayeswaveAnalysis/Files/Frames.py` to point to your `BeyondGRAnalysis` path for the `root_dir` variable. 

This will create a directory of the form
```
BilbyBayeswaveAnalysis/dCS_ELL_SNR
```
where `ELL` is the value of the coupling constant, and `SNR` is the signal-to-noise ratio. Inside will be the frames files in `Frames`, files to run an analysis with `Bilby`, and files to run an analysis with `BayesWave`. 

### Plotting your waveforms

Given your beyond-GR waveforms and injections, you can now plot them using `PlotWaveforms.ipynb` to generate figures like:

[[https://github.com/mariaokounkova/BeyondGRAnalysis/blob/master/Graphics/Wiki/InjectedWaveforms.png|]]

### Additional information

For the very first steps in post-processing a SpEC beyond-GR NR simulation, use the script `Process_dCS_Waveforms.py` which post-processes the  `rhOverM_Extrapolated_N*.h5` and `rMDeltaPsi4_Extrapolated_N*.h5` to create `BackgroundStrain.h5` and `DeltaStrain.h5`. Note that you do not need to do this step for this project as the files are already in the repository - this is only if you are performing a new beyond-GR NR simulation with SpEC. 
