## Code functionality for [MC_Analysis.C](https://github.com/lgaidoni/MPhys/blob/master/Code/MC_Analysis.C)
This file contains the loop function that performs all the analysis on selected ntuples.
ntuples are selected by running one of the AnalysisStart.C macros (For example, [Zee2Jets_AnalysisStart.C](https://github.com/lgaidoni/MPhys/wiki/Zee2Jets_AnalysisStart.C))

When this macro is being processed, if will first of all include the [MC_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.h) header, where the MC_Analysis class is defined. Then it includes the headers belonging to the various analysis types (For example, [Zee2Jets_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/Zee2Jets_Analysis.h))