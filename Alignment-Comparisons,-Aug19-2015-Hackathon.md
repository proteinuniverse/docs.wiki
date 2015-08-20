### First test of small sample of `diamond` output vs `afree`

**Procedure**

On celero, in `/bigdata/PUP`, diamond v0.7.9.58

1. `afree` used to create `xaa-x-xaa.afree.out`
2. `diamond -k 100,000` run on 1st 1000 sequences from aa to create `xaa.small.m8`
3. to create scatterplot for comparing afree scores vs diamond values:
 
  1. process diamond for joining

     `# discard all but first HSP`
     `./first-hit.pl < xaa.small.m8 | \`
     `# remove trailing two characters from MD5 ids`
     `perl -ne 'chomp; ($a,$b,@rst)=split(/\s+/); $a=~s/..$//; $b=~s/..$//; print "$a\_$b @rst\n";' | \` 
     `# sort for unix join command 
     `sort -k1,1 > xaa.small.truncated`

  2. `join -1 1 -2 1 xaa.small.truncated xaa-x-xaa.afree.joinable > test.joined`

**Problems Encountered**

1. `afree` truncates sequence header id to 30 characters, 2 characters shorter than our 32-character long md5 hex codes.  We noted that other bioinformatics programs have been known to do this, such as `clustal`, its not just a problem with `afree`, so we discussed a way to achieve shorter hash codes.  We considered [base64](https://en.wikipedia.org/wiki/Base64) md5 codes as an alternative, 22 characters long, but we were concerned about potential problems down the line with the "+" and "/" characters. 
  
   We located a general base converter perl library, [Math::Fleximal](http://search.cpan.org/~tilly/Math-Fleximal-0.06/lib/Math/Fleximal.pm), which allows us to convert md5_hex to base 62, giving short and safe md5 codes.  Example:

 (This particular implementation is quite slow, which may not be a problem since we will not need to encode protein md5s very often)

2. `diamond` output, like blast output format 7, will report multiple [HSPs](https://en.wikipedia.org/wiki/BLAST#Algorithm) on separate records, which complicated simple joins.  We decided to accept only the top (first) HSP, rather than attempt to merge multiples, because at the end of the day we are most interested in close matches, in which case the top HSP should be the hit we want.


