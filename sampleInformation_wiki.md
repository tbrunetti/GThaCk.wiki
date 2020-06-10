# Running method: sampleInformation

All possible command line arguments for method createSampleSheet:  

<br/> 

| Argument             | Defaults                                     | Description     |
|:--------------------:|:--------------------------------------------:|:---------------:|
| `--bpm`              | **required by user**                         |Full path to bead pool manifest file (.bpm); must be same one used to generate gtc|
|`--gtcDir`            | **required by user**                         |Full path to location of directory/folder containing gtc files to process (files must end in .gtc) -- will not recursively go into sub-directories| 
|`--outDir`            | _optional, default=current working directory_|Full path to directory or folder to output results.  If it path does not exist, program will attempt to create it|
|`--logName`           | _optional, default=`gtcFuncs.log`_           |Name of log file to output, will be created in directory `--outDir`|
|`--modDir`            | _optional, default=current working directory_|Full path to module files .py from github; default is current working directory with modules folder appended|
|`--fileOutName`       |_optional, default=`allSampleInfo.txt`_         |Name of final text file to output, will be created in directory `--outDir`| 


The minimum command required to get sample information from files is the following:
```
python3 gtcFuncs.py sampleInformation --bpm /path/to/manifest.bpm --gtcDir /path/to/gtcLocations/
```  
This would create a tab-delimited text file call `allSampleInfo.txt` using all gtcs located in the argument following `--gtcDir` in  the current working directory, along with a log file called `gtcFuncs.log` in the current working directory.