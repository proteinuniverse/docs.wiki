Gene Lengths for three input sets

![](https://github.com/proteinuniverse/docs/blob/master/Images/gene_lengths.png)

On celero /bigdata/PUP/LengthDistributions

         seq_len -t /bigdata/brettin/Project_LEONE/megahit-b5b8803602f6f05e66d4e737881ae177-HF/final.contigs.20x.10000bp.fa.faa > LEONE.HF.lens

         seq_len -t /bigdata/brettin/Project_LEONE/megahit-b5b8803602f6f05e66d4e737881ae177-LF/final.contigs.20x.10000bp.fa.faa > LEONE.LF.lens

         seq_len -t ../uniparc_active.fasta >uniparc.lens

         R
         > png("gene_lengths.png",width=600)
         > source("length_hists.R")
         > dev.off()
         > q()



Here's the [seq_len](https://github.com/proteinuniverse/docs/blob/master/Scripts/seq_len) script.

Here's the R script: [length_hists.R](https://github.com/proteinuniverse/docs/blob/master/Scripts/length_hists.R)