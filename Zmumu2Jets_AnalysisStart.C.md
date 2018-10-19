## Code functionality for [Zmumu2Jets_AnalysisStart.C](https://github.com/lgaidoni/MPhys/blob/master/Code/Zmumu2Jets_AnalysisStart.C)
This file is a Root macro that will start the analysis specific to Zmumu2Jets

1. Root processes the [MC_Analysis.C](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.C) file, which will be used to perform the analysis.
2. Root books the histograms relevant to Zmumu2Jets.
3. Root runs the loop function defined in MC_Analysis.C
4. Root draws/writes all the histograms out to pdfs and a root file