# Contents

- [Getting PluginEBprot](#getting-pluginEBprot)
- [Quick Start with EBprotWithRatioConversion](#quick-start-with-ebprotwithratioconversion)
  - [Loading the Input Matrix](#loading-the-input-matrix)
  - [Run EBprotWithRatioConversion](#run-peca-core)

# Getting PluginEBprot

Follow the instructions on [Perseus Download and Installation Guide](http://www.coxdocs.org/doku.php?id=perseus:common:download_and_installation) to install PERSEUS.

Follow the instructions on [PluginEBprot Installation](../blob/master/Perseus-PluginEBprot#installing) to install PluginEBprot.

Confirm that PluginEBprot has been successfully installed by checking whether the `EBprot` button is available under `Processing`

![](images/EBprotButton.png)

# Quick Start with EBprotWithConversion

A quick start guide for **EBprotWithConversion** using [Sample Files](../Samples)

## Loading the Input Matrix

1. Select `Generic Matrix Upload` under `Load`  

![](images/genericUpload.png)

2. Select the file path of `EBprotWithConv_Sample.txt` for `File` option

3. Insert the `Sequence` and `Proteins` columns under `Text` columns and insert the rest of the columns (i.e. BC1, BC14, ..., BC46) under `Main` columns. 

4. Press `OK`

![](images/getInputEBConv.png)

## Run EBprotWithRatioConversion

1. Select `EBprotWithRatioConversion` under `EBprot` button

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/selectEBConv.png)

2. Fill out the parameters based on the [Sample Parameters for EBprotWithRatioConversion](../Samples#ebprotwithratioconversion-parameters). Note that you need to deselect the default options using `<` button for `Group X data` when using Sample files. 

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/EBConvparameters1.png)
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/EBConvparameters2.png)

3. Press 'OK' to start running.  
NOTE THAT If you have any anti-virus software running, you might be prompted to give access to `EBprot.MakeGrpData.exe`, `EBprotV2.exe` and `EBprotV2_PLOT.exe`. Please grant access to all of them.

4. At the end of the processing, you will obtain one output matrix and two pdf plots, `DensityPlots_EBprotV2.pdf` and `EBprotV2_PPscoreplot.pdf`
The output matrix is shown on Perseus
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/EBConvoutput.png)
The pdf plots are saved in the `Working Directory` folder
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/EBConvplots.png)


