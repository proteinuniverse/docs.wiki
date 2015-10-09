**Downloading Metagenomes from MG-RAST**

Discussion to come. Current script under development.

**Assemblers and Parameters**

Generally, I'm using megahit as the assembler. I've started running the output of the assemblies through a filter to save contigs that meet minimum thresholds of coverage >= 20 and length >= 10K bases. Not all of the metagenome derived proteins in the NR.BLOCKS directory were generated using these cutoffs.

The parameters for megahit are:
* --cpu-only
* -l 300
* -o megahit-b5b8803602f6f05e66d4e737881ae177-LF
* --input-cmd cat A2*fastq A4*fastq A6*fastq A8*fastq A10*fastq A12*fastq B2*fastq B4*fastq (where the fastq files are the fastq files to assemble)
* --k-min 21
* --k-max 99
* --k-step 10
* --min-count 2

Filtering of the resulting assembled contigs is done using the `filter_megahit_contigs.pl` program

**Gene Callers and Parameters**

Gene calling with prodigal uses the following parameters:
`# call partials`
`/home/brettin/prodigal.v2_50/prodigal -i .//final.contigs.fa -o .//final.contigs.coords.gff -a .//final.cont`
`igs.2nd.faa -f gff -p meta`

`# don't call partials`
`# /home/brettin/prodigal.v2_50/prodigal -i .//final.contigs.fa -o .//final.contigs.coords.gff -a .//final.co`
`ntigs.2nd.faa -f gff -p meta -c -c`


Format Specifications for Contig definition lines and Gene definition lines.