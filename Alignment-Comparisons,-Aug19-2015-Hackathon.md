## First test of small sample of diamond output 
### problems encountered
  1 `afree` truncates sequence header id to xxx characters, which is 2 characters shorter than our md5 hex codes.  We considered md5 [base64](https://en.wikipedia.org/wiki/Base64) codes as an alternative, but we were concerned about potential problems down the line with the "+" and "/" characters.   
   We located a general base converter perl library, [Math::Fleximal](http://search.cpan.org/~tilly/Math-Fleximal-0.06/lib/Math/Fleximal.pm), which allows us to convert md5_hex to base 62, giving short and safe md5 codes.  Example:

 This particular implementation is quite slow, which may not be a problem since we will not need to encode protein md5s very often.
