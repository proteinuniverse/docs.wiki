Celero /bigdata/PUP/MASTER_NRDB/fasta

        
md5.tab files were then awk'ed to produce md5-sequence only 

         awk -F\t {print $1"\t"$4} patric.md5.tab > patric.md5.seq

         time awk -F'\t' '{print $1"\t"$4}' UniParc.md5.tab >UniParc.md5.seq
         819.732u 28.448s 14:24.08 98.1%	0+0k 17090480+69101008io 0pf+0w
