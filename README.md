# Spatially Resolved Chemical Abundances in SBS 0335-052E

**Sara Eberlin**

## Research overview

I began this project in 2022 at the University of Wisconsin–Madison with Drs. Michael Maseda and Christy Tremonti to study the chemical abundances of nearby, extremely metal-poor galaxies that can serve as analogs for galaxies at high redshifts. My aim was to use auroral emission lines to derive chemical abundances and help inform the calibration of strong-line metallicity diagnostics used to characterize galaxies in the early universe.

Using VLT/MUSE observations of SBS 0335-052E, I developed a Python workflow to correct emission-line fluxes for dust attenuation, derive electron temperatures and densities, and map ionic and estimated gas-phase oxygen abundances. I later generalized my analysis into a reusable pipeline incorporating signal-to-noise thresholds and measurement uncertainty propagation.

## Notebooks

- [SBS0335_Analysis.ipynb](SBS0335_Analysis.ipynb): My analysis of SBS 0335-052E, including spatially resolved maps, scientific results, and a discussion of the limitations of my methodology.
- [MUSE_Abundance_Pipeline.ipynb](MUSE_Abundance_Pipeline.ipynb): A reusable version of my analysis, configured and tested on the same galaxy.

## Results

I found a median estimated oxygen abundance of 12 + log(O/H) = 7.217 dex before signal-to-noise cuts and 7.190 dex after applying the cuts. These values are consistent in scale with previously reported regional abundances for the galaxy. Further analysis of measurement uncertainties, selection effects, and the adopted temperature relations is needed before interpreting spatial abundance variations.

## Viewing and running the notebooks

Both notebooks include saved figures and numerical outputs and can be viewed directly on GitHub. To rerun them locally, use Jupyter with Python 3 and install the required packages:

```bash
pip install numpy matplotlib astropy pyneb jupyter
```

The original FITS emission-line maps are not included with the notebooks. To execute the notebooks, place the required co-registered flux maps in a local `data/` directory with the filenames specified in the first code cell. The notebooks expect flux data in HDU 0 and formal flux variances in HDU 1 (configurable in the analysis). To use the pipeline for another galaxy, update the target name, data directory, line-map filenames, and FITS extensions as needed.
