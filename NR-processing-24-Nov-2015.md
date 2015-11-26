Celero /bigdata/PUP/MASTER_NRDB/fasta

Using modified version of [use_md5.pl](https://github.com/proteinuniverse/homology_service/blob/master/scripts/use_md5.pl)  from [proteinuniverse fork](https://github.com/proteinuniverse/homology_service) of kbase/homology_service

create input file of files to be processed, tab separated table, two columns, source and file

         CoreSEED	CoreSEED.faa
         Ensebl_Plants	Ensebl_Plants.faa
         KBase_NR	KBase_NR.faa
         NCBI_NR		NCBI_NR.faa
         patric		patric.faa
         Phytozome	Phytozome.faa
         UniParc		UniParc.faa
   

Create an input file (this was actually done in stages) containing

         time ../../use_md5.pl -i redo_uniparc_input
         UniParc	./UniParc.md5.tab
         626.240u 44.688s 11:19.80 98.6%	0+0k 69318456+76722792io 18pf+0w

 
md5.tab files were then awk'ed to produce md5-sequence only 

         awk -F\t {print $1"\t"$4} patric.md5.tab > patric.md5.seq

         time awk -F'\t' '{print $1"\t"$4}' UniParc.md5.tab >UniParc.md5.seq
         819.732u 28.448s 14:24.08 98.1%	0+0k 17090480+69101008io 0pf+0w


         wc -l UniParc.md5.tab UniParc.md5.seq 
         95179356 UniParc.md5.tab
         95179356 UniParc.md5.seq