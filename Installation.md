# Prerequisites
For using the classifiers:
* Python 3.6
    * NumPy
    * SciPy
    * Pandas
    * scikit-learn
* BEDTools

For using the training pipeline:
* BCFtools
* PLINK

# Install with `pip`
_Recommended_

`$ pip install synthdnm`


# Check installation
```
$ synthdnm --help
usage: 
 _______  __   __  __    _  _______  __   __  ______   __    _  __   __ 
|       ||  | |  ||  |  | ||       ||  | |  ||      | |  |  | ||  |_|  |
|  _____||  |_|  ||   |_| ||_     _||  |_|  ||  _    ||   |_| ||       |
| |_____ |       ||       |  |   |  |       || | |   ||       ||       |
|_____  ||_     _||  _    |  |   |  |       || |_|   ||  _    ||       |
 _____| |  |   |  | | |   |  |   |  |   _   ||       || | |   || ||_|| |
|_______|  |___|  |_|  |__|  |___|  |__| |__||______| |_|  |__||_|   |_|

Version 0.1.0.1    Authors: Danny Antaki, Aojie Lian, James Guevara    
                   Contact: j3guevar@ucsd.health.edu
---------------------------------------------------------------------------------
    synthdnm  -f <in.fam>  -v  <in.vcf.gz>  [-oLgkVh]
    
necessary arguments:
  
  -v, -vcf    PATH    VCF file
  -f, -fam    PATH    PLINK pedigree (.fam/.ped) file
  
optional arguments:

  -g  --gen    STR     human reference genome version [default: hg38]
  
  -h, --help           show this message and exit
     

optional arguments:
  -h, --help            show this help message and exit
  -v VCF, --vcf VCF
  -f FAM, --fam FAM
  -g {hg19,hg38}, --gen {hg19,hg38}
  -i INFO, --info INFO
```