## Code functionality for [MC_Analysis.C](https://github.com/lgaidoni/MPhys/blob/master/Code/MC_Analysis.C)
This file contains the loop function that performs all the analysis on selected ntuples.
ntuples are selected by running one of the AnalysisStart.C macros (For example, [Zee2Jets_AnalysisStart.C](https://github.com/lgaidoni/MPhys/wiki/Zee2Jets_AnalysisStart.C))

When this macro is being processed, if will first of all include the [MC_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.h) header, where the MC_Analysis class is defined. Then it includes the headers belonging to the various analysis types (For example, [Zee2Jets_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/Zee2Jets_Analysis.h))

### [Heading in markdown](#anchor-thing)

When the loop function is called, it will first check the data it intends to use exists. If it does not, it will not run. Then it loops over the total number of entries.

At this point, it will then load the tree belonging to the entry number specified by jentry.

When the actual analysis is performed a check will be made for the AnalysisType, which is passed to the MC_Analysis class in a parameterised constructor when the MC_Analysis class is created.

If one of the analysis types has been set, then first of all, the initial cut function will be run.