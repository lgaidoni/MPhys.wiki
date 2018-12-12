# Code functionality for [Generic_Functions.h](https://github.com/lgaidoni/MPhys/blob/master/Code/Headers/Generic_Functions.h)

These functions are generic to all analyses, or are used in multiple other functions, and have been made to be as generic as possible.

## [`void Legend_Creator(vector<TH1F*> histograms)`](#Legend_Creator)
### Inputs
`vector<TH1F*> histograms` This is the vector of histograms created by `Histogram_Return(AnalysisType, DataType)`.

### Functionality
This function will create the legend for the majority of histograms.

### Returns
This function does not return anything, but it does draw the legend on the active canvas.

## [`void Legend_Creator_For_Fit(vector<TH1F*> histograms)`](#Legend_Creator_For_Fit)
### Inputs
`vector<TH1F*> histograms` This is the vector of histograms created by `Histogram_Return(AnalysisType, DataType)`.

### Functionality
This function is for drawing the legend on the fitted QCD weighting graphs, as it requires different sizes.

### Returns
This function does not return anything, but it does draw the legend on the active canvas.

## [`void Legend_Creator_For_Two(vector<TH1F*> histograms, int SelectedProcess1, int SelectedProcess2)`](#Legend_Creator_For_Two)
### Inputs
`vector<TH1F*> histograms` This is the vector of histograms created by `Histogram_Return(AnalysisType, DataType)`.

`int SelectedProcess1` This is the QCD process, with the number given by `Process_Selector(Process)`.

`int SelectedProcess1` This is the EW process, with the number given by `Process_Selector(Process)`.

### Functionality
This function is for drawing the legend on the QCD + EW graphs used to calculate cross section, as it requires different sizes.

### Returns
This function does not return anything, but it does draw the legend on the active canvas.

## [`vector<TH1F*> Set_Histogram_Styles(vector<TH1F*> histograms)`](#Set_Histogram_Styles)
### Inputs
`vector<TH1F*> histograms` This is the vector of histograms created by `Histogram_Return(AnalysisType, DataType)`.

### Functionality
This function sets the colours, fill styles, and fill colours for all the different processes in the histogram.

### Returns
This function returns the same vector of histograms it is given.

## [`vector<TH1F*> Histogram_Return(string AnalysisType, string DataType)`](#Histogram_Return)
### Inputs
`string AnalysisType` This is the Analysis Type (Electron, Muon, Tau, Etc).

`string DataType` This is the Data Type (ljet_0_ljet_1_mass, lep_0_p4_Pt, Etc).

### Functionality
This function will fill a vector with all the histograms of the given Data Type for the given Analysis Type

### Returns
This function will return a vector containing 1D histograms `vector<TH1F*>`.

## [`Histogram_Namer`](#Histogram_Namer)
This function has 3 different forms; for a 1D histogram, a 1D stack, and just a string.
### Inputs
1. `void Histogram_Namer(TH1F* histogram, string DataType)` Takes a TH1F histogram, and DataType.
2. `void Histogram_Namer(THStack* histogram, string DataType)` Takes a THStack, and DataType.
3. `string Histogram_Namer(string DataType)` Takes DataType.
### Functionality
All forms of this function will use DataType to determine the x-axis title appropriate for said Data Type.
### Returns
1. `void Histogram_Namer(TH1F* histogram, string DataType)` Returns the TH1F Histogram given, with a named x-axis.
2. `void Histogram_Namer(THStack* histogram, string DataType)` Returns the THStack given, with a named x-axis.
3. `string Histogram_Namer(string DataType)` Returns a string with the x-axis title.
## [`void Draw_Region(string DataType)`](#Draw_Region)
### Inputs
`string DataType` This is the Data Type (ljet_0_ljet_1_mass, lep_0_p4_Pt, Etc).
### Functionality
This function will use DataType to determine the region the Data Type is in, and draw some latex text to reflect that.
### Returns
This function does not return anything, but does draw latex text on the active canvas
## [`void Draw_Region_For_Fit(string DataType)`](#Draw_Region_For_Fit)
### Inputs
`string DataType` This is the Data Type (ljet_0_ljet_1_mass, lep_0_p4_Pt, Etc).
### Functionality
This function will use DataType to determine the region the Data Type is in, and draw some latex text to reflect that; better formatted for the fitted QCD weighting graphs.
### Returns
This function does not return anything, but does draw latex text on the active canvas
## [`void Draw_Region_For_Two(string DataType)`](#Draw_Region_For_Two)
### Inputs
`string DataType` This is the Data Type (ljet_0_ljet_1_mass, lep_0_p4_Pt, Etc).
### Functionality
This function will use DataType to determine the region the Data Type is in, and draw some latex text to reflect that; better formatted for the QCD + EW graphs used to calculate cross section.
### Returns
This function does not return anything, but does draw latex text on the active canvas
## [`DrawHistogram`]
### Inputs
### Functionality
### Returns
## [`DrawHistogram_Quiet`]
### Inputs
### Functionality
### Returns
## [`DrawHistogram_PRE_SEARCH_CONTROL`]
### Inputs
### Functionality
### Returns
## [`DrawHistogram_PRE_SEARCH_CONTROL_EXCEPT`]
### Inputs
### Functionality
### Returns
## [`Process_Combiner`]
### Inputs
### Functionality
### Returns
## [`void Process_Stacker(string AnalysisType, string DataType, string DataTypeHistogram)`](#Process_Stacker)
### Inputs
`string AnalysisType` This is the Analysis Type (Electron, Muon, Tau, Etc).

`string DataType` This is the Data Type (ljet_0_ljet_1_mass, lep_0_p4_Pt, Etc).

`string DataTypeHistogram` This is the File Name for the histogram to be saved to.
### Functionality
This function will stack all processes on top of one another for a given Analysis Type, and a given Data Type, then draw out the histogram to the file specified (DataTypeHistogram) in the directory `../../Output-Files/Final_Graphs/`.
### Returns
This function does not return anything, but does write out a histogram to a file.
## [`DrawStackedProcesses`]
### Inputs
### Functionality
###Returns
## [`CombineAllProcesses_AnalysisType`]
### Inputs
### Functionality
###Returns
## [`InvariantMass`]
### Inputs
### Functionality
###Returns
## [`DeltaPhi`]
### Inputs
### Functionality
###Returns
## [`DeltaEta`]
### Inputs
### Functionality
###Returns
## [`DeltaRCalc`]