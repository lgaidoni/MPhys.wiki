# Guide to Generating QCD+EW Weighting and Obtaining Cross Section

1. Open the program by calling `root MC_Analysis.C` from the `~/MPhys/Code` directory.
2. Call [`Cross_Section_Calculation_QCD_EW_ll_Specific`](https://github.com/lgaidoni/MPhys/wiki/Fitting_Functions.h#Cross_Section_Calculation_QCD_EW_ll_Specific), using values of m and c obtained from [`Draw_Weighted_Histo_And_Ratio`](https://github.com/lgaidoni/MPhys/wiki/Generating-QCD-fits-and-re-weighting-parameters) (with weight set as false) and setting scale to false for the unscaled graph, or true for the scaled graph. ID should be the ID of the EW VBF process that is having its Cross Section calculated.
- Zee2jets = 308092
- Zmm2jets = 308093
- Ztt2jets = 308094
3. Regardless of the scale setting, the cross section will be calculated, displayed, and written to a file.