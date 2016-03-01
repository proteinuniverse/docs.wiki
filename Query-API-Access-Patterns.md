## Query API 

_trying to move to a concrete document before the BNL hackathon_

### Definitions, terminology

* sequence - string sequence (not the fasta sequence)
* sequence id - _i.e._ from header from fasta sequence file
* md5 - hexadecimal md5 computed from protein sequence, all caps and all whitespace and trailing stop removed
* source_type - _i.e._ "reference", "isolate", "metagenome"
     + "reference" - one of several reference databases
     + "isolate"  - a isolated whole genome assembly 
     + "metagenome" - ANL processed metagenome
* match_threshold - some to-be-determined low-end match parameters (%id, length, etc)



### Similarity matrix

At the base level, accessed by md5 only.

    get_matches( [ list of md5s ], match_threshold )

  

### Metadata

