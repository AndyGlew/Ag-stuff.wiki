
[[Test - GitHub wiki pasting images]]

[[Test ‐ GitHub wiki pasting images]]

The first link does not find a page.

The second does.

Although they appear identical, cat -v or od -xc show that the second link is UTF-8.

I.e. GitHub handles "-" hyphen in page names by
* in links: making it be the UTF-8 character "HYPHEN"
* in URLs: -hyphens are preserved, but spaces are mapped to hyphens, so the URL does not roundtrip with the link "slug"
** Test---Wiki-page-names-and-links-with-special-characters

| What | Value |
|---|---|
| Character name | HYPHEN |
| Hex code point | 2010 |
| Decimal code point | 8208 |
| Hex UTF-8 bytes | E2 80 90 |
| Octal UTF-8 bytes | 342 200 220 |
| UTF-8 bytes as Latin-1 characters bytes | â <80> <90> |


<pre>
$ bash 1106 $>  cat -v a

[[Test - GitHub wiki pasting images]]

[[Test M-bM-^@M-^P GitHub wiki pasting images]]
</pre>

<pre>
$ bash 1109 $>  od -tc -tx1 a
0000000  \n   [   [   T   e   s   t       -       G   i   t   H   u   b
         0a  5b  5b  54  65  73  74  20  2d  20  47  69  74  48  75  62
0000020       w   i   k   i       p   a   s   t   i   n   g       i   m
         20  77  69  6b  69  20  70  61  73  74  69  6e  67  20  69  6d
0000040   a   g   e   s   ]   ]  \n  \n   [   [   T   e   s   t     342
         61  67  65  73  5d  5d  0a  0a  5b  5b  54  65  73  74  20  e2
0000060 200 220       G   i   t   H   u   b       w   i   k   i       p
         80  90  20  47  69  74  48  75  62  20  77  69  6b  69  20  70
0000100   a   s   t   i   n   g       i   m   a   g   e   s   ]   ]  \n
         61  73  74  69  6e  67  20  69  6d  61  67  65  73  5d  5d  0a
0000120
</pre>

