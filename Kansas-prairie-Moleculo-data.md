Hello,

I accidentally deleted this page by trying to click to another. 

Plus, feel free to re-post the original post. 

The assembly paper describing this paper has been accepted in mSystems:
Moleculo long-read sequencing facilitates assembly and genomic binning from complex soil metagenomes" by Richard White III, Eric Bottos, Taniya Roy Chowdhury, Jeremy Zucker, Colin Brislawn, Carrie Nicora, Sarah Fansler, Kurt Glaesemann, Kevin Glass, and Janet Jansson [Paper #mSystems00045-16R1]

please feel free to contact me for data. raw937@gmail.com

Sorry  

Here is the original post:
Soil samples were from three sites in the Konza Prairie Biological Station (KPBS), a Long–Term Ecological Research (LTER) site representative of native tallgrass prairie in the Flint Hills of eastern Kansas. DNA from all three soil samples was combined and sequenced using Moleculo.

data on accum1: /mnt/soil/Kansas_moleculo/

These are the assembled "long reads" from 384 wells of Moleculo sequencing. Assembly done with Illumina proprietary software.

Moleculo_report

MiSeq data were also generated (2x300 bp reads) for 18 "samples": triplicates from each of the three soil samples were used and these nine samples were sequenced before and after a 48 hour incubation with glycine.

data on accum1: /mnt/soil/Kansas_miseq/

Assembly with Celera assembler

Input

celero $ ls -lhL White-moleculo_LongRead.fastq 
-rw-r--r-- 1 stevens stevens 1.5G Aug 20 11:37 White-moleculo_LongRead.fastq

Outputs

celero $ ls -lh $(find Celera-assembly/|grep 9-terminator|grep fasta$)
-rw-r--r-- 1 boisvert boisvert 2.8M Aug 20 17:28 Celera-assembly/white-dir/9-terminator/white-prefix.ctg.fasta
-rw-r--r-- 1 boisvert boisvert  16M Aug 20 17:28 Celera-assembly/white-dir/9-terminator/white-prefix.deg.fasta
-rw-r--r-- 1 boisvert boisvert 2.8M Aug 20 17:28 Celera-assembly/white-dir/9-terminator/white-prefix.scf.fasta
-rw-r--r-- 1 boisvert boisvert 310M Aug 20 17:29 Celera-assembly/white-dir/9-terminator/white-prefix.singleton.fasta
-rw-r--r-- 1 boisvert boisvert  19M Aug 20 17:28 Celera-assembly/white-dir/9-terminator/white-prefix.utg.fasta

Length distribution

get_fasta_stats.pl - Last Modified: October 20, 2010

Contig statistics for fasta file:'white-prefix.scf.fasta'

Number of Contigs=336, Total bp=2795918, Shortest=4377, Longest=22838,
Average length=8321.2, Average GC%=56.4%, Non-ACGT bases=3,
Longest Run of non-ACGT Bases=2, Total non-ACGT bases on contig ends=0,
Longest Run of Ns=2, Total Ns on contig ends=0
Median=7699, Mode=(6324, 6827, 7277, 7366, 7699, 7787, 7983, 9169) occurs 2 times

Histogram of sequence lengths

Maximum          (Each '*' represents 1 occurrences,
Bases   Count     '+' represents 1/2 '*')
4440    1       |*
4810    2       |**
5180    0       |
5550    3       |***
5920    5       |*****
6290    14      |**************
6660    34      |**********************************
7030    38      |**************************************
7400    40      |****************************************
7770    37      |*************************************
8140    31      |*******************************
8510    25      |*************************
8880    21      |*********************
9250    12      |************
9620    15      |***************
9990    10      |**********
10360   7       |*******
10730   9       |*********
11100   4       |****
11470   3       |***
11840   3       |***
12210   4       |****
12580   2       |**
12950   1       |*
13320   2       |**
13690   0       |
14060   2       |**
14430   0       |
14800   1       |*
15170   0       |
15540   1       |*
15910   1       |*
16280   0       |
16650   1       |*
17020   1       |*
17390   1       |*

