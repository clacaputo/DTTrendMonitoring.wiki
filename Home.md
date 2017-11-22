Welcome to the DTTrendMonitoring wiki!

# DT Trend Plots

Code for DT trend plots by F. Cavallo
* provides the logic for the efficiencies computation 
* Vs inst. Luminosity, PU, Run Number

Code stored in the main repository folder: [`EfficiencyMonitor.h`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/EfficiencyMonitor.h), [`EfficiencyMonitorRun.C`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/EfficiencyRun.C), [`EfficiencyMonitorLumiPU.C`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/EfficiencyLumiPU.C), [`run.C`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/run.C).

Run:

     root -l run.C

# DT Trend Plots Vs Integrated Luminosity

1. Store all quantities needed for Eff computation together per Run Number, DT station, DT wheel in a .csv file
2. Create a JSON file with the Run Numbers and lumi section contained in the sample used
3. Use brilcalc for int. Lumi info, saving them in a new .csv
4. Combine the Eff file with the int. Lumi file in order to have the int.
Lumi value related to each Run Number
5. The final file contains all the informations needed for the Eff Vs int. Lumi plots and it could be:
    * open as a TTree
    * store in a database
    * read with different plotting tools

## Step 1

Producing the .csv file: 

     root -l run.C

The [`EfficiencyMonitorRun.C`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/EfficiencyRun.C) is modified in order to store, for each DT station and DT wheel, the efficiency numerator and denominator values with respect to the run number.

## Step 2

[`createJSONs.py`](https://github.com/clacaputo/DTTrendMonitoring/blob/master/createJSONs.py)



# ...To Be Continued