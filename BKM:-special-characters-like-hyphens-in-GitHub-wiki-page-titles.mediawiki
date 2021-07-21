==  [[BKM: special characters like hyphens in GitHub wiki page titles]] ==

See https://github.com/gollum/gollum/issues/764 "Dashes in wiki page titles are silently replaced with spaces #764".

As is common with many web tools GitHub pseudo-Gollum wiki pages have [[URL-encoded or Percent-encoded|https://en.wikipedia.org/wiki/Percent-encoding]] page titles packed into  the page URL.

To obtain the visual effect use a character that looks very similar to a dash, but isn't one, in this case a hyphen. This ‐ isn't the same character as this one -.

Workaround  not being able to use a normal ASCII "-"  in GitHub wiki URLs by using unicode characters  that  appear to be the same visually.  ‐ (Hyphen or U+2010) as opposed to the - (Hyphen-Minus or U+002D). &#8208; and &%8208;. 

Unfortunately you can't put such  numeric codes in the human writable page title, since they are themselves URL encoded.   Workaround by using your favorite way of typing arbitrary Unicode.  e.g.  in Microsoft office apps on Windows 2010 alt+X. or by copy/paste from an example. 

(I (Ag) have a speech command "unicode <character-name>",  although I have not yet implemented all of the character names, since many of the unique character names are difficult to pronounce, and it only works in Microsoft office apps so far.)

{|  printed | Name | hex | html  | comment 
|- | HYPHEN |  U+2010 | &%8208; |   Looks like -  in page titles,  but survives URL encoding
|- - | HYPHEN-MINUS | U+002D | &#45 |  traditional ASCII  hyphen -  converted to space in GitHub wiki  page titles
|-    |  SOFT-HYPHEN | 
|-    |  NON-BREAKING-HYPHEN | U+2011 | | Looks like -  in page titles,  but survives URL encoding
|}


‐

(See [[Wiki and other


