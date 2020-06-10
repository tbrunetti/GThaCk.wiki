# Welcome to the GThaCk wiki!

### Arguments available to all methods   
The following arguments are either required or available to use by all four methods: _manipulateGTCs, createSampleSheet, getIntensities, sampleInformation_
| Argument  | Defaults                                     | Description        |
|:---------:|:--------------------------------------------:|:------------------:|
| `--bpm`   | **required by user**                         |Full path to bead pool manifest file (.bpm); must be same one used to generate gtc|
|`--gtcDir` | **required by user**                         |Full path to location of directory/folder containing gtc files to process (files must end in .gtc) -- will not recursively go into sub-directories| 
|`--outDir` | _optional, default=current working directory_|Full path to directory or folder to output results.  If it path does not exist, program will attempt to create it|
|`--logName`| _optional, default=`gtcFuncs.log`_           |Name of log file to output, will be created in directory `--outDir`|
|`--modDir` | _optional, default=current working directory_|Full path to module files .py from github; default is current working directory with modules folder appended|  

<br/>

### Arguments specific to method: manipulateGTCs
In addition to the requirement of arguments `--bpm` and `--gtcDir` the following are also required/possible arguments to add at runtime specific to this method and an extension to the base argument options:  
| Argument    | Defaults                 | Description      |
|:-----------:|:------------------------:|:----------------:|
|`--updates`  | **required by user**     |Full path to file containing snps and/or metadata to update. An example file can be found [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/example_gtcManipulationFile_input.txt) or a detailed explanation can be found [here](https://github.com/tbrunetti/GThaCk/wiki/manipulateGTCs_wiki#teasing-out-the---updates-file).|
|`--overrides`|_optional, default=`None`_|a tab-delimited text file to temporarily update the snp listed in the bpm file (not GTC!), one snp per line, of snp name and allele change.  Ex: rs12248560.1    [T/A], will update allele rs12248560.1 to have alleles T and A instead of what is listed on the bpm.  An example file can be found [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/override.txt).|  

<br/>  

For more detailed information please read the [manipulateGTCs wiki here](https://github.com/tbrunetti/GThaCk/wiki/manipulateGTCs_wiki).  Schematics and detailed images and use are listed.  

<br/>  


### Arguments specific to method: createSampleSheet
In addition to the requirement of arguments `--bpm` and `--gtcDir` the following are also required/possible arguments to add at runtime specific to this method and an extension to the base argument options::  
| Argument             | Defaults                            | Description      |
|:--------------------:|:-----------------------------------:|:----------------:|
|`--config`            |**required by user**                 |Path and name to configuration file. An example file can be found [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/sampleSheet.cfg).|
|`--sampleSheetUpdates`|_optional, default=`None`_           |Path and name of samplesheet updates.  Tab-delimited with following headers required: patientName, DOB, sex, mrn, instrumentID. An example file can be found [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/example_sampleSheetUpdates.txt).|
|`--fileOutName`       |_optional, default=`sampleSheet.csv`_|Name of final samplesheet file to output, will be created in directory `--outDir`|  

<br/>

For more detailed information please read the [createSampleSheet wiki here](https://github.com/tbrunetti/GThaCk/wiki/createSampleSheet_wiki).  Schematics and detailed images and use are listed.


### Arguments specific to method: sampleInformation
In addition to the requirement of arguments `--bpm` and `--gtcDir` the following are also possible arguments to add at runtime specific to this method and an extension to the base argument options:: 
| Argument             | Defaults                            | Description      |
|:--------------------:|:-----------------------------------:|:----------------:|
|`--prefix`       |_optional, default=None_|string prefix to name image files, will be created in directory `--outDir`.  If nothing is provided the following png files will be created and overwritten: `callRatePlots.png`, `gc10Plots.png`, `logrDevPlots.png`|
|`--fileOutName`       |_optional, default=`allSampleInfo.txt`_|Name of final tab-delimited file to output, will be created in directory `--outDir`|  

<br/>

For more detailed information please read the [sampleInformation wiki here](https://github.com/tbrunetti/GThaCk/wiki/sampleInformation_wiki).  Schematics and detailed images and use are listed.

