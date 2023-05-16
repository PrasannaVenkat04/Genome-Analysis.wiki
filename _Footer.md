# METHODS

### Analyses Performed
*  Reads preprocessing: trimming + quality check (before and after) 
* Metagenome assembly 
* Binning 
* Quality check of assembly and bins 
* Functional annotation 
* Basic phylogenetic placement of bins (Taxonomic ID) 
* Analyses of activity (expression level) of different bins 

## Reads Quality control
The first step of analysing the raw data in checking its quality. Both the DNA and RNA data were run through FastQC to evaluates its quality. The metagenome sequences used in this project were sequenced using Illumina (Paired.fastqc files). Post QC the RNA was trimmed using the tool Trimmomatic which removed out the following

*adapter sequences
* the leading and trailing bases with quality below 3
* sequences where the average quality per base is below 15 in a 4-base wide sliding window
* all reads shorter than 36 bases. 
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/993c6eb2-83ba-4601-98dc-624524c83499)
