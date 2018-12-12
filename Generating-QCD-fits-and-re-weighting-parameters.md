# Guide to Generating QCD fits and re-weighting parameters

1. Open the program by calling `root MC_Analysis.C` from the `~/MPhys/Code` directory.
2. Call [`Draw_Weighted_Histo_And_Ratio`](https://github.com/lgaidoni/MPhys/wiki/Fitting_Functions.h#Draw_Weighted_Histo_And_Ratio), initially setting m anc c to be one, and setting weight as false.

For Example:

`Draw_Weighted_Histo_And_Ratio("Electron", "ljet_0_ljet_1_mass_CONTROL", "Zee", 1, 1, 50, false)`

3. Running this will give a graph, which will be saved to a file, and values for m(p1) and c(p0)
4. Now call the function again, setting m and c to what was just obtained, and setting weight to be true.

For Example:

`Draw_Weighted_Histo_And_Ratio("Electron", "ljet_0_ljet_1_mass_CONTROL", "Zee", -0.0002323, 1.027, 50, true)`

5. This will give a graph the newly weighted process (The parameters for this newly weighted graph should only be used to describe the graph, and should not be used for weighting of any kind).