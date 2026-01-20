# Introduction

iSLAT (the interactive Spectral-Line Analysis Tool) is a python package that provides an interactive interface for the visualization, exploration, and analysis of molecular spectra. Synthetic spectra are made using a simple slab model written by Simon Bruderer and originally described in [Banzatti et al. 2012](https://ui.adsabs.harvard.edu/abs/2012ApJ...745...90B/abstract); the code uses molecular data from [HITRAN](https://hitran.org/) ([Gordon et al. 2022](https://www.sciencedirect.com/science/article/pii/S0022407321004416)). iSLAT has been developed and currently tested on spectra at infrared wavelengths as observed at different resolving powers (R = 700-90,000) with: JWST-MIRI, Spitzer-IRS, VLT-CRIRES, IRTF-ISHELL. Examples of these spectra are included for users to practice with the tool functionalities across a range of resolving powers. iSLAT has been built as a flexible tool that should work with one-dimensional molecular spectra observed with other instruments too, provided some requirements are met (see below). iSLAT is presented and described in [Jellison et al. 2024](https://ui.adsabs.harvard.edu/abs/2024arXiv240204060J/abstract). A screenshot of iSLAT's GUI is provided here:


# Table of Contents

# HITRAN data
At first launch by the user, iSLAT will download from [HITRAN](https://hitran.org/) the data for a default list of molecules: H2, H2O, CO, CO2, CH4, HCN, NH3, OH, C2H2, C2H4, C2H6, C4H2, HCN, HC3N and some of their isotopologues. These datafiles are stored into the folder "HITRANdata" and are available to load and use in iSLAT (see below). Any additional molecule or isotopologue can be downloaded from HITRAN using the "HITRAN query" function in iSLAT. The current HITRAN data release as of 2024 is described in [Gordon et al. 2022](https://ui.adsabs.harvard.edu/abs/2022JQSRT.27707949G/abstract). As of version 4.05, we have included two line lists provided in [Arabhavi et al. 2024](https://ui.adsabs.harvard.edu/abs/2024Sci...384.1086A/abstract) and the HITEMP line lists for CO and H2O; if you use these, please cite the respective references. A new HITRAN release (2024) is expected in 2025.

# Acknowledgements
- McCaskill et al., in prep. (version 5)
- [Jellison et al. 2024](https://ui.adsabs.harvard.edu/abs/2024arXiv240204060J/abstract) (version 4)
- [Johnson et al. 2024](https://doi.org/10.5281/zenodo.12167854) (version 4)
- [Banzatti et al. 2025](https://ui.adsabs.harvard.edu/abs/2025AJ....169..165B/abstract) (if you use the "MIRI_general" line list)
- [LMFIT](https://lmfit.github.io/lmfit-py/index.html) (if you use any of the fitting functions in iSLAT), plus other packages as appropriate.