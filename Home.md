# Welcome to the GThaCk wiki!

### Arguments available to all methods   
The following arguments are either required or available to use by all four methods: _manipulateGTCs, createSampleSheet, getIntensities, sampleInformation_
| Argument  | Defaults                                     | Description     |
|:---------:|:--------------------------------------------:|:---------------:|
| `--bpm`   | **required by user**                         |                 |
|`--gtcDir` | **required by user**                         |                 | 
|`--outDir` | _optional, default=current working directory_|                 |
|`--logName`| _optional, default=`gtcFuncs.log`_           |                 |
|`--modDir` | _optional, default=current working directory_|                 |  

<br/>

### Arguments specific to method: manipulateGTCs
In addition to the requirement of arguments `--bpm` and `--gtcDir` the following are also required/possible arguments to add at run time:  
| Argument    | Defaults                 | Description |
|:-----------:|:------------------------:|:-----------:|
|`--updates`  | **required by user**     |             |
|`--overrides`|_optional, default=`None`_|             |  

<br/>  

For more detailed information please read [manipulateGTCs wiki here](https://github.com/tbrunetti/GThaCk/wiki/manipulateGTCs_wiki).  Schematics and detailed images and use are listed.  

<br/>  


### Arguments specific to method: createSampleSheet
In addition to the requirement of arguments `--bpm` and `--gtcDir` the following are also required/possible arguments to add at run time:  
| Argument             | Defaults                            | Description |
|:--------------------:|:-----------------------------------:|:-----------:|
|`--config`            |**required by user**                 |             |
|`--sampleSheetUpdates`|_optional, default=`None`_           |             |
|`--fileOutName`       |_optional, default=`sampleSheet.csv`_|             |  

<br/>

For more detailed information please read [createSampleSheet wiki here](https://github.com/tbrunetti/GThaCk/wiki/createSampleSheet_wiki).  Schematics and detailed images and use are listed.
