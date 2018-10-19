# Code functionality for all Analysis.h files

This page describes how the Analysis.h files work, and details the functions called inside [MC_Analysis.C](https://github.com/lgaidoni/MPhys/wiki/MC_Analysis.C)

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

## [`_FillAllData_PostCut()`](#post-cut-fill)
The `_FillAllData_PostCut()` function will fill the final version of desired histograms. At this point data generated in [`_GenerateVariables()`](https://github.com/lgaidoni/MPhys/wiki/%5BAnalysis-Type%5D_Analysis.h#generate-variables) will most likely be used, so make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure the data you are trying to fill can be filled.

## [`_DrawHistos()`](#draw-histos)
The `_DrawHistos()` function will draw all the histograms, output them individually to a pdf file, and save them all to a .root file.

Firstly, the function will create a new [TFile](https://root.cern.ch/doc/master/classTFile.html) called Histograms. This will be saved to the ROOTFilePath variable declared below it.

Then it will work out whether to create a new file or recreate an existing one depending on whether one already exists.

Once this is finished, it will then draw/save all the histograms using either the [DrawHistogram](https://github.com/lgaidoni/MPhys/wiki/Generic_Functions.h#draw-histogram) function, or the [DrawHistogram_OldCanvas](https://github.com/lgaidoni/MPhys/wiki/Generic_Functions.h#draw-histogram-old) (if you don't want to generate a new canvas)

Both `DrawHistogram` functions take the following inputs:

`DrawHistogram(histogram, canvas name, histogram name, x axis title, canvas x size, canvas y size, bool for log y axis, output file name)`

At this point the custom histograms created will be used, so make sure to follow the [Booking Histograms Guide](https://github.com/lgaidoni/MPhys/wiki/Booking-Histograms-Guide) to ensure the histograms being drawn can be done so without errors.