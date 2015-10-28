Celero   /bigdata/PUP/TimingTests

          time diamond makedb --in nruni.samp.1.aaa.fa -d nruni.samp.1.aaa
          1.120u 0.028s 0:00.60 190.0%	0+0k 0+45672io 0pf+0w

          time diamond blastp -k1000000 -d nruni.samp.1.aaa -q nruni.samp.1.aaa.fa -a self.1 -t xxx
          18.696u 11.512s 0:12.19 247.7%	0+0k 0+13736io 0pf+0w