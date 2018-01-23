# Content

- [Getting PluginEBprot](#getting-pluginebprot)
- [Quick Start with EBprotV2.GrpComparisons](#quick-start-with-ebprotv2grpcomparisons)
  - [Loading the Input Matrix](#loading-the-input-matrix)
  - [Run EBprotV2.GrpComparisons](#run-ebprotv2grpcomparisons)
- [Quick Start with EBprotV2](#quick-start-with-ebprotv2)
  - [Loading the Input Matrix](#loading-the-input-matrix-1)
  - [Run EBprotV2](#run-ebprotv2)

# Getting PluginEBprot

Follow the instructions on [Perseus Download and Installation Guide](http://www.coxdocs.org/doku.php?id=perseus:common:download_and_installation) to install PERSEUS.

Follow the instructions on [PluginEBprot Installation](..#installing) to install PluginEBprot.

Confirm that PluginEBprot has been successfully installed by checking whether the `EBprot` button is available under `Processing`

![](images/selectEBConv.png)

# Quick Start with EBprotV2.GrpComparisons

A quick start guide for **EBprotV2.GrpComparisons** using [Sample Files](../blob/master/Samples#ebprotv2grpcomparisons-parameters)

## Loading the Input Matrix

1. Select `Generic Matrix Upload` under `Load`  

![](images/genericUpload.png)

2. Select the file path of `EBprotV2GrpComp_Sample.txt` for `File` option

3. Insert the `Sequence` and `Proteins` columns under `Text` columns and insert the rest of the columns (i.e. BC1, BC14, ..., BC46) under `Main` columns. 

4. Press `OK`

![](images/getInputEBConv.png)

## Run EBprotV2.GrpComparisons

1. Select `EBprotV2.GrpComparisons` under `EBprot` button

![](images/selectEBConv.png)

2. Fill out the parameters based on the [Sample Parameters for EBprotWithRatioConversion](../blob/master/Samples#ebprotv2grpcomparisons-parameters). Note that you need to deselect the default options using `<` button for `Group X data` when using Sample files. 

![](images/EBConvparameters1.png)
![](images/EBConvparameters2.png)

3. Press 'OK' to start running.  
NOTE THAT If you have any anti-virus software running, you might be prompted to give access to `EBprot.MakeGrpData.exe`, `EBprotV2.exe` and `EBprotV2_PLOT.exe`. Please grant access to all of them.

4. At the end of the processing, you will obtain one output matrix and two pdf plots, `DensityPlots_EBprotV2.pdf` and `EBprotV2_PPscoreplot.pdf`.  

The output matrix is shown on Perseus  
![](images/EBConvoutput.png)

The pdf plots are saved in the `Working Directory` folder  

![](images/EBConvplots.png)

# Quick Start with EBprotV2

A quick start guide for **EBprotV2** using [Sample Files](../blob/master/Samples#ebprotv2-parameters)

## Loading the Input Matrix

1. Select `Generic Matrix Upload` under `Load`  

![](images/genericUpload.png)

2. Select the file path of `EBprotV2_Sample.txt` for `File` option

3. Insert the `Sequence` and `Proteins` columns under `Text` columns and insert the rest of the columns (i.e. TN/ERPR, TN/HER2) under `Main` columns. 

4. Press `OK`

![](images/getInputEBV2.png)

## Run EBprotV2

1. Select `EBprotV2` under `EBprot` button

![](images/selectEBV2.png)

2. Fill out the parameters based on the [Sample Parameters for EBprotV2](../blob/master/Samples#ebprotv2-parameters). Note that you need to deselect the default options using `<` button for `Group X data` when using Sample files. 

![](images/EBV2parameters.png)

3. Press 'OK' to start running.  
NOTE THAT If you have any anti-virus software running, you might be prompted to give access to `EBprotV2.exe` and `EBprotV2_PLOT.exe`. Please grant access to all of them.

4. At the end of the processing, you will obtain one output matrix and two pdf plots, `DensityPlots_EBprotV2.pdf` and `EBprotV2_PPscoreplot.pdf`.  

The output matrix is shown on Perseus  
![](images/EBV2output.png)

The pdf plots are saved in the `Working Directory` folder  

![](images/EBV2plots.png)

