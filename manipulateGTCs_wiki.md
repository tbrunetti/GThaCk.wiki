# Running method: manipulateGTCs

### Overview of manipulateGTCs operations  

<br/>  

[![](https://github.com/tbrunetti/GThaCk/blob/develop/examples/manipulateGTCs.png)](https://github.com/tbrunetti/GThaCk/blob/develop/examples/manipulateGTCs.png)

All possible command line arguments for method manipulateGTCs:  

<br/>  

| Argument    | Defaults                                     | Description     |
|:-----------:|:--------------------------------------------:|:---------------:|
| `--bpm`     | **required by user**                         |                 |
|`--gtcDir`   | **required by user**                         |                 | 
|`--updates`  | **required by user**                         |                 |
|`--overrides`|_optional, default=`None`_                    |                 |  
|`--outDir`   | _optional, default=current working directory_|                 |
|`--logName`  | _optional, default=`gtcFuncs.log`_           |                 |
|`--modDir`   | _optional, default=current working directory_|                 |  

<br/>  

The minimum command required to manipulate gtc files is the following:  

```
python3 gtcFuncs.py manipulateGTCs --bpm /path/to/manifest.bpm --gtcDir /path/to/gtcLocations/ --updates myUpdates.txt
```  


An example of the format of `myUpdates.txt` (file can be renamed) can be see [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/example_gtcManipulationFile_input.txt) in [examples/example_gtcManipulationFile_input.txt](https://github.com/tbrunetti/GThaCk/blob/develop/examples/example_gtcManipulationFile_input.txt)  

**It must be a tab-delimited file!**  

_For sample update and metadata line:_
*  first column = must start with the character ">" for each new sample directly followed by the name of the base gtc
*  second column = name of new gtc to be created
*  third column = comma-separate list of keyword in gtc to update.  Keywords must be followed by "=" (no spaces before or after).  Possible keywords are the following: sampleName, sentrixBarcode, plateName, well, and sex.  Only use keywords that need to be updated.  Any keywords not listed will inherit the value of the base gtc file.

_For snp updates_
*  one snp per line
*  first column = the name of the snp list in bpm file
*  second column = the alleles to change it to.  Must always be an allele pair.
*  The snps are update for the sample until the next sample is reached as determined by the next ">" character of metadata

Another option that is available exclusively to the method manipulateGTCs is the `--overrides` argument.  If a snp call needs to be updated in the bpm it can be made using this argument using an overrides file.  This **does not** create an updated bpm file, it is merely used so that a gtc can pass validation due to misrepresentation of a wrong allele(s).  The bpm file is updated within the scope of the running program, however, it will not write out a new bpm, only the original bpm will persist.  An example of an override file can be seen [here](https://github.com/tbrunetti/GThaCk/blob/develop/examples/override.txt) in [examples/override.txt](https://github.com/tbrunetti/GThaCk/blob/develop/examples/override.txt).

Here is an example of how that would look like on the command line:
```
python3 gtcFuncs.py manipulateGTCs --bpm /path/to/manifest.bpm --gtcDir /path/to/gtcLocations/ --updates examples/example_gtcManipulationFile_input.txt --overrides examples/override.txt --outDir /path/to/output/Directory/
```

