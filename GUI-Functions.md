# Table of Contents



# Quick reference for main functions
(Definitions and instructions are also available by hovering over GUI elements.)

## General functions (top of the GUI)
* HITRAN query: opens up a window where you can select and dowload any molecules or isotopologues available in HITRAN; you need to run this first if you wish to use any molecule that is not part of the default list above.

* Default molecules: load the default list of molecules for the GUI; this list includes: H2O, OH, HCN, CO2, C2H2, CO.

* Add molecule: loads a molecule into the list of available molecules at the top left of the GUI; the new molecule must already be downloaded from HITRAN and stored in a .par file in the folder "HITRANdata"; the user can also load multiple times the same molecule, as long as different labels are assigned (for instance to simultaneously plot different temperature components of a same molecule).

* Save parameters: save in an output file the current model parameters (T, R, N) for each molecule, plus the distance, RV, FWHM, and broadening values set by users for any input spectrum; the output file will have the same name as the input observed spectrum plus "-molsave.csv" and will be stored in the folder iSLAT/SAVES.

* Load parameters: loads previously saved model parameters from output file created with "Save Parameters" from the folder iSLAT/SAVES; it will use the input spectrum file name to identify the correct save file, so if you change the input spectrum name make sure you update the save filename too.

* Export models: export specific or all model spectra in an output csv file in the folder iSLAT/MODELS.

## Spectral analysis functions

* Selecting a line: by dragging a region in the top spectrum plot, the spectral region gets visualized in the bottom left plot with the addition of the individual transitions that dominate the emission; the strongest of these transitions is highlighted in orange and its properties are reported in the text box at the bottom left of the GUI. Starting with version 4.04, other lines can be selected interactively in this plot and the population diagram by clicking on them; this new feature allows users to explore and save different lines within the same selected range.

* Save line: save the currently selected line into an output csv file that will include all its line parameters; this function needs the definition of an output file in the box "Output Line Measurements" that will be saved in the LINESAVES folder.

* Fit line: fit selected line with a Gaussian function using [LMFIT](https://lmfit.github.io/lmfit-py/index.html); full fit results are reported on terminal, and a selection in the GUI text box.

* Show saved lines: marks in the plot all lines saved into the file selected in "Input Line List" (this list can be one of those provided with iSLAT, or one you make using the "Save Line" function).

* Fit saved lines: this is the same as "Fit line" but it fits in one shot all lines defined in the "Input Line List" and will save their measurements in the LINESAVES folder in the file defined in the "Output Line Measurements" box. The output will also include rotation diagram values for each line, which you can use to make a rotation diagram like the one in the GUI, but with measured lines instead of a model.

* Show atomic lines: marks and labels atomic lines from the list provided in the folder LINELISTS

* Find single lines: identifies and marks isolated lines using the value in "Line separ." as their spectral separation.

* Molecule drop-down menu: select which molecule is considered for the zoomed-in plot, the rotation diagram, the "Find single lines" function, and the "Save line" function.

* Single slab fit: fit single slab model for molecule selected in the drop-down menu; it needs a line flux measurement file as "Input line list", which can be made by running the "Fit saved lines" function (see above).

* Line De-blender: extract individual transitions from blended feature selected in the Line Inspection Plot; it uses LMFIT and gaussian functions, where centroid and FWHM can be given a tolerance range in the GUI (the fit assumes line centroids from HITRAN for the selected molecule, and FWHM as fixed by the user in the FWHM box). The results are saved into /LINESAVES.