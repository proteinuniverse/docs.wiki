**MaxBin**
 * paper: http://www.microbiomejournal.com/content/2/1/26/abstract
 * software: http://downloads.jbei.org/data/microbial_communities/MaxBin/MaxBin.html

MaxBin takes as input the metagenome contigs or scaffolds and also information about coverage. Coverage can be in a tab-delimited text file (contig_id TAB abundance_value) or if you provide the raw reads, MaxBin will use bowtie to map the reads and determine coverage for each contig.  Once contigs are binned, MaxBin also uses FragGeneScan to find genes and then looks for the presence of 107 core genes in each bin to predict the "completeness" of a genome within a bin.


**crAss**
 * software: http://edwards.sdsu.edu/crass/
