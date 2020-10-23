# Download tutorial files

TODO

# Run SynthDNM classifiers

`$ synthdnm -v test.vcf.gz -f test.ped -o test.output.bed`


# Run SynthDNM training procedure

The training procedure consists of three steps.
1. Create the training dataset from an input VCF and input ped file:

`$ synthdnm-build -v input.vcf.gz -f input.ped -o output.training.txt`

2. Use the training dataset to train a classifier:

`$ synthdnm-train -i training.txt --snp`

3. Use the trained classifier:

`$ synthdnm -v test.vcf -f test.ped -c clf.joblib`


