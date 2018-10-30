# Guide to Booking Custom Histograms

If a histogram that isn't based on an existing leaf needs to be filled, invariant mass for example, then a custom histogram will need to be made. This guide will detail the process for creating a custom histogram.

## 1. [Custom_Histogram_Names.txt](https://github.com/lgaidoni/MPhys/blob/master/Code/Custom_Histogram_Names.txt)

Place the section header with `##`; then enter the name, followed by a colon (NO SPACES!), followed by the comment. 

For example:

```
##SECTION HEADER
Variable:This is a comment describing the variable
```

## 2. [Histogram_Book_Generation.py](https://github.com/lgaidoni/MPhys/wiki/Histogram_Book_Generation.py)

Then run this script to generate the variable and booking functions.

## 3. [[Analysis Type]_Analysis.h](#analysis-type)

These additions should be made to the [AnalysisType_Analysis.h](https://github.com/lgaidoni/MPhys/wiki/%5BAnalysis-Type%5D_Analysis.h) file. 

1. Add its book function to the [`_BookHistos()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#book-histos) function
```C++
Book_variable(bins, min, max);
```
2. Add the variable plotted in the histogram to the [`_GenerateVariables()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#generate-variables) function and fill it as appropriate
```C++
variable = variableCalculator(input1, input2);
```
3. Fill the PRE version of the histogram in the [`_FillAllData_PreCut()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#pre-cut-fill) function
```C++
h_variable_PRE->Fill(variable);
```
4. (**OPTIONAL**) Use it to perform selection cuts in the [`_Cut()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#cut) function

5. Fill the final version of the histogram in the [`_FillAllData_PostCut()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#post-cut-fill) function
```C++
h_variable->Fill(variable);
```
6. Draw the histogram by adding either the `_DrawHistogram()` or `_DrawHistogram_OldCanvas()` functions to the [`_DrawHistos()`](https://github.com/lgaidoni/MPhys/wiki/AnalysisType_Analysis.h#draw-histos) function, and passing it the histogram where appropriate
```C++
DrawHistogram(h_variable, "h_variable", "h_variable", "", 600, 400, false, "h_variable.pdf", AnalysisType);
DrawHistogram(h_variable_PRE, "h_variable_PRE", "h_variable_PRE", "", 600, 400, false, "h_variable_PRE.pdf", AnalysisType);
```