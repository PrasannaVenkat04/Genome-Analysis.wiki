## Analyses Performed
*  Reads preprocessing: trimming + quality check (before and after) 
* Metagenome assembly 
* Binning 
* Quality check of assembly and bins 
* Functional annotation 
* Basic phylogenetic placement of bins (Taxonomic ID) 
* Analyses of activity (expression level) of different bins 

# Reads Quality Control and Preprocessing
The first step of analysing the raw data in checking its quality. Both the DNA and RNA data were run through FastQC to evaluates its quality. The metagenome sequences used in this project were sequenced using Illumina (Paired.fastqc files). Post QC the RNA was trimmed using the tool Trimmomatic which removed out the following

* adapter sequences
* the leading and trailing bases with quality below 3
* sequences where the average quality per base is below 15 in a 4-base wide sliding window
* all reads shorter than 36 bases. 

### Trimmed DNA 
Per base quality of trimmed DNA sample (SRR4342129_1):
![DNA_Trimmed](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/001e60c3-ff70-4b7c-b879-591243bf8dbc)

***

### Untrimmed RNA
Per base quality of untrimmed RNA sample (SRR4342137_1):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/1078d83d-ec2e-4c06-ac87-03b251eb05a5)

***

### Trimmed RNA (With Trimmomatic)
Per base quality of trimmed paired RNA sample (SRR4342137_1P):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/39f6be3e-4922-4800-8daf-6985a4d2f6a2)

***

Per base quality of trimmed paired RNA sample (SRR4342137_1UP):
![per_base_quality](https://github.com/PrasannaVenkat04/Genome-Analysis/assets/129098411/8799f59f-8f3d-4f11-9145-1533e319f544)

***

_What is the structure of a FASTQ file?_
* It is a text-based file that uses 4 lines per sequence. These 4 lines include the sequence identifier, the raw sequence letters, "+" with the same sequence identifier as the first, and the quality values for the sequence in the second line (in ASCII characters).

_How is the quality of the data stored in the FASTQ files? How are paired reads
identified?_
* The quality is stored as ASCII characters, where each character depicts a different Q score. The paired reads have the same file name with an indicator at the end of the name. The forward and reverse reads are indicated with a 1 and 2 with the sequence title respectively.

_How is the quality of your data?_
*All the DNA and RNA sequences are of good quality. The Q scores indicate the same. The scores lie between 30 to 40  

_How many reads have been discarded after trimming?_
* The RNA before trimming sums up to a total of 13,04,686 sequences, which is reduced to 7,98,024. On the whole 5,06,662 sequences have been discarded.

_How can this affect your future analyses and results?_
* As a result of the removal of adapters and poor base calls, the results would improve. It would produce more accurate and be less prone to incorrect findings. With a smaller transcriptome or fewer expressions, however, the loss of so much data would also have an impact on the findings. The quantity of reads and the quality of the reads are thus trade-offs. The output would still have most of the reads even if a significant amount of the data were eliminated. Therefore, it shouldn't have a significant negative impact on the analyses.

_How is the quality of your data after trimming?_
* The quality depends on the Phred scores(Q). Any sequence with a score of 20 is considered a bad quality. In this case, the scores lie in the range of 29-40, which states that the quality of the sequences are good.

_What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?_
* The issues can be due to various set of sequence repeats. Primers, adapters sequences are attached to the reads during the amplification and sequencing and they need to be removed before running any kind of analysis. Accumulation of these short reads could deplete the sequence quality and even further in the analysis they may interfere with the results. These reads may affect the mapping and alignment of the sequences further down the analysis. Hence these reads need to be trimmed before the start of analysis. 

_What do the LEADING, TRAILING and SLIDINGWINDOW options do?_
* LEADING: delete all bases at the beginning of a sequence which is N or below a quality threshold that the user defines
* TRAILING: delete all bases at the end of a sequence which is N or below a quality threshold that the user defines
* SLIDINGWINDOW: scan the reads with a sliding window whose size is defined by the user, calculating the average score and cutting when the average quality per base drops below the quality score defined by the user.

***

### Conclusion
The DNA that had been trimmed already had sufficient quality. The FastQC analysis revealed that the untrimmed RNA's quality was insufficient for further processing. The read quality have much improved after trimming. In comparison to unpaired reads, coupled reads have higher quality.

