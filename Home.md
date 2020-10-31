# SynthDNM User Guide

## Introduction 

SynthDNM is a machine learning pipeline + a set of classifiers used for predicting de novo mutations from VCFs. It is an open-source software written in Python, and uses a novel training method to train classifiers from "synthetic" DNMs obtained from private, inherited variants found in VCFs. We also provide a set of pre-trained random forest classifiers that can readily be used to predict DNMs from VCFs genotyped with the GATK "best practices workflow" for germline short variant discovery (SNPs + Indels).

Required inputs include a VCF file and a pedigree file (.fam or .ped).

If you want to use our pretrained classifiers, then the main steps are: extraction of putative DNMs (which creates a text file containing putative DNMs with corresponding features) and prediction (which uses the text file for prediction, and outputs a BED file containing classification scores for the DNMs). You may then want to filter out the predicted variants that fall inside STR, segmental duplication, and unmapped regions, which you can do using BEDtools. Finally, ANNOVAR (or another annotation tool) can be used to find common variants, which should then be filtered out as well.

Our training pipeline requires a VCF and pedigree file as input. It first filters out multiallelic variants and annotates VCF files using BCFtools. It then uses PLINK to find private, inherited variants (which will serve as positive training examples for training the classifiers). It also find all putative DNMs from the VCF file, which will serve as negative training examples.


## Prerequisites
For using the classifiers:
* Python 3.6
    * NumPy
    * SciPy
    * Pandas
    * scikit-learn
    * Joblib


For using the training pipeline:
* BCFtools
* PLINK

## Install with `conda` and `pip`
SynthDNM requires the above libraries. We have provided a YAML file that can be downloaded in the Releases section:

`$ wget https://github.com/james-guevara/synthdnm/releases/download/synthdnmv0.1.3/synthdnm.yml`

Then you can use this YAML file to create an environment like so:

`$ conda env create -f synthdnm.yml`


Afterward, we recommend you download our synthdnm package via `pip`.

_Recommended_

`$ pip install synthdnm`


## Check installation
```
$ synthdnm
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
  
  -v, --vcf    PATH    VCF file
  -f, --fam    PATH    PLINK pedigree (.fam/.ped) file
  
optional arguments:

  -e, --extract_features                             flag that disable classification (if you only want to extract features)
  -s, --snp_classifier                       PATH    path to snp classifier joblib file [default is pretrained classifier] 
  -l, --indel_classifier                     PATH    path to indel classifier joblib file [default is pretrained classifier]
  -g  --gen                                  STR     human reference genome version [default: hg38]
  
  -h, --help           show this message and exit
     
synthdnm: error: the following arguments are required: -v/--vcf, -f/--fam
```

## Mini-tutorial

We have provided tutorial files (includes a VCF and a PED file) which you can download from our Releases section. These, along with our pre-trained classifiers, should show you how to run the training procedure and our classification procedure.

Download the tutorial files and classifier files:

`$ wget https://github.com/james-guevara/synthdnm/releases/download/synthdnmv0.1.3/tutorial_files.tar.gz`

`$ wget https://github.com/james-guevara/synthdnm/releases/download/synthdnmv0.1.3/classifiers.tar.gz`


The training procedure will use the VCF to output multiple files, including intermediate files from PLINK, an annotated VCF containing only private inherited variants, and a final output file that contains the training set that you can use to train classifiers. To run the training procedure, run this command:

`synthdnm-build -v tutorial.vcf.gz -f tutorial.ped`


The classification procedure uses our classifiers by default (though you can provide your own classifiers obtained by the training procedure). Here is how to run the command to call DNMs from a VCF using our pre-trained classifiers.

`synthdnm -v tutorial.vcf.gz -f tutorial.ped`

(Make sure the classifiers are in your current working directory.)  

This will output a .bed file and feature files containing predicted DNMs.

## Misc
In our standard workflow, we use bed regions file to filter our list of final DNM calls. We will provide links to these files.

Files with .fam extensions are outputted by PLINK, so the pedigree file that you use as input should have the .ped extension.


## Credits
## Authors:
* Aojie Lian
    * lianaojie@csu.edu.cn
* James Guevara
    * guevara.james@gmail.com
* Danny Antaki
    * dantaki@ucsd.edu

## Acknowledgements:
* Jonathan Sebat
    * Sebat Lab (http://sebatlab.ucsd.edu/)
