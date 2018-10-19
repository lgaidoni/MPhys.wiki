# Code functionality for all Analysis.h files

## [`_BookHistos()`](#book-histos)
The `_BookHistos()` function will book all histograms relevant to the analysis type. Make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure these histograms can be used without error. The Histogram booking functions for 1D histograms will take bins, minimum value, and maximum value as inputs to the function. 

For example:
```C++
int bins = 100;
double min = 0;
double max = 100000;

Book_elec_0_iso_ptvarcone20(bins, min, max);
```

## [`_InitialCut()`](#initial-cut)
The `_InitialCut()` function will perform the 'initial cut'. This cut is to ensure that any data attempting to be used further on actually exists. For example, when analysing an electron pair, include here the code to ensure the detector actually detected two electrons:
```C++
if (n_elec == 2) cout << "Rest of the code" << endl;
```

This function should return false if you do not want to cut an event, and will return true at the end if no conditions for not cutting are met. 

For Example:
```C++
//False means do not cut
if (Zee2Jets_InitialCut() == false)  cout << "Rest of the code" << endl;
```
## [`_GenerateVariables()`](#generate-variables)
The `_GenerateVariables()` function will generate any variables that want to be plotted by custom histograms. These variables will most likely be calculated by functions in [Generic_Functions.h](https://github.com/lgaidoni/MPhys/wiki/Generic_Functions.h). Make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure the data you are trying to generate can be generated.

## [`_FillAllData_PreCut()`](#pre-cut-fill)
The `_FillAllData_PreCut()` function will fill the PRE version of desired histograms, should a comparison of before and after the cut be needed. At this point data generated in [`_GenerateVariables()`](https://github.com/lgaidoni/MPhys/wiki/%5BAnalysis-Type%5D_Analysis.h#generate-variables) will most likely be used, so make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure the data you are trying to fill can be filled.

## [`_Cut()`](#cut)
The `_Cut()` function will perform the main cut. This cut should be done on more important data. For example, ensuring ΔR is less than a certain value, or ensuring the paths of the two electrons are not too close to each other.

This function should return false if you do not want to cut an event, and will return true at the end if no conditions for not cutting are met. 

For Example:
```C++
//False means do not cut
if (Zee2Jets_InitialCut() == false)  cout << "Rest of the code" << endl;
```

At this point data generated in [`_GenerateVariables()`](https://github.com/lgaidoni/MPhys/wiki/%5BAnalysis-Type%5D_Analysis.h#generate-variables) will most likely be used, so make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure the data you are trying to cut can be cut.
