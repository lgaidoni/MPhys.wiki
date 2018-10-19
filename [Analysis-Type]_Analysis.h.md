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
if (n_elec == 2)
```