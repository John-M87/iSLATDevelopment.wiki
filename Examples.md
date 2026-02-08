This page will show some example uses of iSLAT code and functions.

# Example Data Files
iSLAT's release includes some continuum-subtracted spectra of protoplanetary disks that users can use to get familiar with iSLAT and its applications across a range of resolving powers:

* one M-band spectrum from iSHELL with R~60,000 (FZ Tau) from [Banzatti et al. 2023a](https://ui.adsabs.harvard.edu/abs/2023AJ....165...72B/abstract)
* two spectra from MIRI with R~2000-3000 (CI Tau and FZ Tau) from [Banzatti et al. 2023b](https://ui.adsabs.harvard.edu/abs/2023ApJ...957L..22B/abstract) and [Pontoppidan et al. 2024](https://ui.adsabs.harvard.edu/abs/2023arXiv231117020P/abstract), respectively
* one spectrum from Spitzer-IRS with R~700 (CI Tau) from [Banzatti et al. 2020](https://ui.adsabs.harvard.edu/abs/2020ApJ...903..124B/abstract) , reduced as described in [Pontoppidan et al. 2010](https://ui.adsabs.harvard.edu/abs/2010ApJ...720..887P/abstract)

The original spectra (not continuum-subtracted) are or will be available on [spexodisks.com](https://github.com/spexod/iSLAT/blob/master/www.spexodisks.com). Users who wish to use any of these spectra in their research work should use the original data and cite the original publication papers.

# Code Usage Example
This repository features a collection of example notebooks demonstrating some ways to use the iSLAT API without using the GUI directly. The example notebooks are:

- # DataTypes
-- DataTypes_Overview
- - Molecule_Examples
- - MoleculeDict_Examples
- - MoleculeLineList_Examples
- # Interactive Widgets
- - Bulk_Parameter_Explorer
- - Intensity_Parameter_Explorer
- - Interactive_FullSpectrumPlot
- - Interactive_Line_Inspection
- - Interactive_Molecule_Parameters
- - Low_Level_Spectrum_Viewer
- - Molecule_Selector_Dropdown
- - Side_by_Side_Comparison
- - Spectrum_Builder_Interactive
- - Visibility_Toggles
- # Plotting
- - Animated_Parameter_Evolution
- - Plotting_Examples