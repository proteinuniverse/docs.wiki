### First test of small sample of `diamond` output vs `afree`
**problems encountered**

1. `afree` truncates sequence header id to 30 characters, 2 characters shorter than our 32-character long md5 hex codes.  We noted that other bioinformatics programs have been known to do this, such as `clustal`, its not just a problem with `afree`, so we discussed a way to achieve shorter hash codes.  We considered [base64](https://en.wikipedia.org/wiki/Base64) md5 codes as an alternative, 22 characters long, but we were concerned about potential problems down the line with the "+" and "/" characters. 
  
   We located a general base converter perl library, [Math::Fleximal](http://search.cpan.org/~tilly/Math-Fleximal-0.06/lib/Math/Fleximal.pm), which allows us to convert md5_hex to base 62, giving short and safe md5 codes.  Example:

 (This particular implementation is quite slow, which may not be a problem since we will not need to encode protein md5s very often)

2. `diamond` output, like blast output format 7, will report multiple [HSPs](https://en.wikipedia.org/wiki/BLAST#Algorithm) on separate records, which complicated simple joins.  We decided to accept only the top (first) HSP, rather than attempt to merge multiples, because at the end of the day we are most interested in close matches, in which case the top HSP should be the hit we want.



