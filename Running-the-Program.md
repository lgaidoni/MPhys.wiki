# Running the Complete Analysis

In order to run the complete analysis:
1. Run the `Run_All_Analyses.sh` script in the MPhys/Code folder
2. When that has finished, run `root MC_Analysis.C -l -b` to open root, make sure working directory is MPhys/Code
3. Run the command `CombineAllProcesses()` in root
4. Run the command `Draw_All_Stacked_Processes()` in root

# Running One Specific Analysis (Z->e+e-, Z->μ+τ-, etc)

In order to run a specific analysis:
1. Run `root MC_Analysis.C -l -b` to open root, make sure working directory is MPhys/Code
2. Run `Run_All_Analyses(AnalysisType, Particles)`
AnalysisType, Particles can be:
* "Electron", "ee"
* "Muon", "mm"
* "Tau", "tt"
* "ElectronMuon", "em"
* "ElectronTau", "et"
* "MuonTau", "mt"
3. Run the command `CombineAllProcesses_AnalysisType(AnalysisType)` in root
4. Run the command `DrawStackedProcesses(AnalysisType)` in root

# Running One Specific Process Analysis (QCD Zee, ttb, etc)

In order to only run an analysis on a specific process:
1. Run `root MC_Analysis.C -l -b` to open root, make sure working directory is MPhys/Code
2. Type `Start` into the terminal and press tab twice to autocomplete to show different files to analyse
3. Select one file, for example, `Start_Sh221_PDF30_Zee2jets_Min_N_TChannel_Analysis(AnalysisType, Particles)` where AnalysisType and Particles are defined above