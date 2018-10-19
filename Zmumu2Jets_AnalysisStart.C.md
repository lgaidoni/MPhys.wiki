## Code functionality for [Zmumu2Jets_AnalysisStart.C](https://github.com/lgaidoni/MPhys/blob/master/Code/Zmumu2Jets_AnalysisStart.C)
This file is a Root macro that will start the analysis specific to Zmumu2Jets

1. Root processes the [MC_Analysis.C](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.C) file, which will be used to perform the analysis.
2. Root creates a new object of type MC_Analysis (defined in [MC_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.h)), using the Zmumu2Jets ntuple, and tells MC_Analysis to make use of the [Zmumu2Jets](https://github.com/lgaidoni/MPhys/wiki/%5BAnalysis-Type%5D_Analysis.h) functionaliy
3. Root books the histograms relevant to Zmumu2Jets.
4. Root runs the [loop function](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.C#loop-function) defined in MC_Analysis.C
5. Root draws/writes all the histograms out to pdfs and a root file