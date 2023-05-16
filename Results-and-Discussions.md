
## Analyses Performed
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

### Trimmed DNA 
Per base quality of trimmed DNA sample (SRR4342129_1):
![DNA_Trimmed](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/001e60c3-ff70-4b7c-b879-591243bf8dbc)

### Untrimmed RNA
Per base quality of untrimmed RNA sample (SRR4342137_1):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/1078d83d-ec2e-4c06-ac87-03b251eb05a5)

### Trimmed RNA (With Trimmomatic)
Per base quality of trimmed paired RNA sample (SRR4342137_1P):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/39f6be3e-4922-4800-8daf-6985a4d2f6a2)

Per base quality of trimmed paired RNA sample (SRR4342137_1UP):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/8799f59f-8f3d-4f11-9145-1533e319f544)

_How many reads have been discarded after trimming?_
* The RNA before trimming sums up to a total of 13,04,686 sequences, which is reduced to 7,98,024. On the whole 5,06,662 sequences have been discarded.