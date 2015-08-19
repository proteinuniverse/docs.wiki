### md5-centric view of data

Given an md5 id, what information can we get about it

**md5 -> list of similar md5s (from the all-by-all matrix)**

> essentially the non-zero columns from the row matching the md5

**md5 -> metadata**

* PUP-generated data
  * metagenome matches
     * genomic address
        * metagenome id or name
        * contig id
        * position (starting, stoping, strand whatever)
     * _science info_
        * what is this metagenome?

  * isolated genome matches (maybe PUP does not do this)

* non-PUP generated data
  * for genomic matches 
    * genomic address
       * genome or strain id
       * position (starting, stop, strand etc)
    * science info
  * for non-genomic matches
    * _science info_
