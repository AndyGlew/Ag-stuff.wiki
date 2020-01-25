Beware: pages like https://help.github.com/en/github/writing-on-github
seem to be describing AsciiDoc markup, not the Markdown used in GitHub wiki pages.

https://github.github.com/gfm seem to be more specifically the Markdown used in the GitHub wiki.



# Headings

Basic heading to work, using # ## ## as usual

# Styling text:

~~hello~~ there
~~ hello ~~

* single asterisk as word * bold *
does the style stuff **seemed ** to work
 
oh, this is effing annoying!!!: It seems that to bold text like an individual word there can be no spaces between the rapping characters and the word  
* FAIL: `** bold **` --> ** bold **
* OKAY: `**bold**` --> **bold**


* `**bold**` --> **bold**
  * `__bold__` --> __bold __
* `* italic *` --> * italic *
  * `*_ italic _` --> * italic * 
* `~ strikethrough ~` --> ~ strikethrough ~
* `** bold _ nested italic _ more bold **` --> ** bold _ nested italic _ more bold **
* `*** bold italic***` --> *** bold italic***

~~
Can I strikethrough multiple lines?
Line #1
line #2
~~


# TOC - Table Of Contents [FAIL]

`[[_TOC_]]`
[[_TOC_]]

# Macros [FAIL]
It doesn't look like Gollum macros are enabled by default on the Gollum base GitHub wiki.

Undoubtedly disabled for security. Doesn't mean I would like to be able to use them.


## AllPages
`<<AllPages()>>`:
<<AllPages()>>


## GlobalTOC
<<GlobalTOC()>>

