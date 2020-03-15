# Running method: createSampleSheet
<br/>  

All possible command line arguments for method manipulateGTCs:  

<br/> 

| Argument             | Defaults                                     | Description     |
|:--------------------:|:--------------------------------------------:|:---------------:|
| `--bpm`              | **required by user**                         |                 |
|`--gtcDir`            | **required by user**                         |                 | 
|`--config`            |**required by user**                          |                 |
|`--outDir`            | _optional, default=current working directory_|                 |
|`--logName`           | _optional, default=`gtcFuncs.log`_           |                 |
|`--modDir`            | _optional, default=current working directory_|                 |
|`--sampleSheetUpdates`|_optional, default=`None`_                    |                 |
|`--fileOutName`       |_optional, default=`sampleSheet.csv`_         |                 | 


The minimum command required to manipulate gtc files is the following:
```
python3 gtcFuncs.py createSampleSheet --bpm /path/to/manifest.bpm --gtcDir /path/to/gtcLocations/ --config examples/sampleSheet.cfg
```

Here is an example of how that would look like on the command line:
```
python3 gtcFuncs.py createSampleSheet --bpm /path/to/manifest.bpm --gtcDir /path/to/gtcLocations/ --outDir /path/to/gtcLocations/ --config examples/sampleSheet.cfg --sampleSheetUpdates updateSampleSheet.txt
