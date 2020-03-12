Beware: pages like https://help.github.com/en/github/writing-on-github
seem to be describing AsciiDoc markup, not the Markdown used in GitHub wiki pages.

https://github.github.com/gfm seem to be more specifically the Markdown used in the GitHub wiki.



# Headings

Basic heading to work, using # ## ## as usual

## FAIL: no section editing

I really do wish I had the ability to edit just a section, not the entire page. One gets addicted to that functionality. Especially when transclusion is not working as seems to be the case on the GitHub wiki.


# Styling text:
 
This is effing annoying!!!: It seems that to bold text like an individual word there can be no spaces between the rapping characters and the word. 
* FAIL: `** bold **` --> ** bold **
* OKAY: `**bold**` --> **bold**
Things like this are wired to begin to hate Markdown and other wiki markup languages. Bloody inconsistencies.

* `**bold**` --> **bold**
  * `__bold__` --> __bold__
* `*italic*` --> *italic*
  * `*_italic_` --> *italic* 
* `~strikethrough~` --> ~strikethrough~
* `**bold _nested italic_ more bold**` --> **bold _nested italic_ more bold**
* `***bold italic***` --> ***bold italic***

~~BEGIN DELETION:
Can I strikethrough multiple lines?
Line #1.
Line #2.
Yes, I can strikethrough multiple lines, but I must obey the "no spaces between the markup characters like tilde ~~ and the text to which is applied" (which I find quite annoying).
END DELETION.~~




# Transclusion [FAIL]

I really hope the transclusion works, although I would not be surprised if it doesn't.

Here is a link to the include target, [[IncludeTest]]
`[[include:IncludeTest]]` --> [[include:IncludeTest]]

I am disappointed but not surprised to find that transclusion, even just single inclusion, is disabled on the GitHub wiki.

?? This may be something else I want to add by an external script ??


# TOC - Table Of Contents [FAIL]

`[[_TOC_]]`
[[_TOC_]]

Darn, I really want tables of contents on my wiki pages. Undoubtedly I will have to generate them off-line, and merge them into the GitHub wiki get repo. Which will mean that they will nearly always be out of date.


# Macros [FAIL]
It doesn't look like Gollum macros are enabled by default on the Gollum base GitHub wiki.

Undoubtedly disabled for security. Doesn't mean I would like to be able to use them.


## AllPages [FAIL]
`<<AllPages()>>`:
<<AllPages()>>


## GlobalTOC [FAIL]
<<GlobalTOC()>>

## Navigation [FAIL]
<<Navigation()>>



# Escaping tags

I have already been escaping arbitrary syntax by backtick: `[[link-disabled]]`.
You can also disable it by a single quote: '[[link-disabled]] or `'[[link-disabled]]`. The difference seems to be what formatting is applied.

# CODE BLOCKS

## triple backtick

```
this 
   is
  a
code block
```
## 3+ tildes

~~~~
this 
   is
  a
code block
~~~~

## Syntax highlighted code blocks

` ```ruby `

```ruby
def foo
    puts 'bar'
end
```

Q: is there a syntax highlighting package suitable for my work, e.g. RISC-V assembly (possibly), but more general ad hoc notations (probably not)?

# Colors [FAIL]

I really like using colored text and background/highlighting for emphasis in my wiki pages. So far I have not been able to find them in the GitHub wiki/Gollum/Markdown.   Last time I used AsciiDoc I had to use an external script if I remember correctly.

# Paragraphs spread across multiple lines

~~~
Some wikis merge lines of similar indentation into the same line and/or paragraph. 
Typically requiring a blank line to separate paragraphs.
This text is several different lines.

Here is a 1st line.
Here is a 2nd line.
Here is 1/3 line.

This is a very very long line that I'm going to just keep saying words and words and words to. well, not exactly this line, but the the next,  the classic _Lorem ipsum_:

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis ac tellus et risus vulputate vehicula. Donec lobortis risus a elit. Etiam tempor. Ut ullamcorper, ligula eu tempor congue, eros est euismod turpis, id tincidunt sapien risus a quam. Maecenas fermentum consequat mi. Donec fermentum. Pellentesque malesuada nulla a mi. Duis sapien sem, aliquet nec, commodo eget, consequat quis, neque. Aliquam faucibus, elit ut dictum aliquet, felis nisl adipiscing sapien, sed malesuada diam lacus eget erat. Cras mollis scelerisque nunc. Nullam arcu. Aliquam consequat. Curabitur augue lorem, dapibus quis, laoreet et, pretium ac, nisi. Aenean magna nisl, mollis quis, molestie eu, feugiat in, orci. In hac habitasse platea dictumst.


Now I'm going to try to change the indentation between successive lines.
above was the 1st, and this is the 2nd, line that is completely left aligned.
    This is the 3rd line, but it is the gun indented in the input text.

   Here is a paragraph
   that is completely indented, 
   from the very beginning.
~~~

giving:

Some wikis merge lines of similar indentation into the same line and/or paragraph. 
Typically requiring a blank line to separate paragraphs.
This text is several different lines.

Here is a 1st line.
Here is a 2nd line.
Here is 1/3 line.

This is a very very long line that I'm going to just keep saying words and words and words to. well, not exactly this line, but the the next,  the classic _Lorem ipsum_:

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis ac tellus et risus vulputate vehicula. Donec lobortis risus a elit. Etiam tempor. Ut ullamcorper, ligula eu tempor congue, eros est euismod turpis, id tincidunt sapien risus a quam. Maecenas fermentum consequat mi. Donec fermentum. Pellentesque malesuada nulla a mi. Duis sapien sem, aliquet nec, commodo eget, consequat quis, neque. Aliquam faucibus, elit ut dictum aliquet, felis nisl adipiscing sapien, sed malesuada diam lacus eget erat. Cras mollis scelerisque nunc. Nullam arcu. Aliquam consequat. Curabitur augue lorem, dapibus quis, laoreet et, pretium ac, nisi. Aenean magna nisl, mollis quis, molestie eu, feugiat in, orci. In hac habitasse platea dictumst.


Now I'm going to try to change the indentation between successive lines.
above was the 1st, and this is the 2nd, line that is completely left aligned.
    This is the 3rd line, but it is the gun indented in the input text.

   Here is a paragraph
   that is completely indented, 
   from the very beginning.

CONCLUSIONS:
* blank lines seem to be the main paragraph separator
   * except for syntax like * for bullets and # for headings
* indentation in the source text seems to be ignored, which can make for easier reading

# OK: [[HTML tables]] 

# Redirects

I would like to have redirects e.g. for page aliasing.

This has been discussed in 	

   <https://github.com/gollum/gollum/issues/1023>: 
   This functionality has been implemented in the 5.x branch.

but it appears not to be installed in the GitHub wiki.

NOT TRUE: The mechanism may be YAML FrontMatter (as below)

See https://github.com/gollum/gollum/wiki/5.0-release-notes#Support-for-redirects

Gollum 5.x now supports redirects. This works via a YAML file called [[.redirects.gollum]] which should be located in and committed to the root of the gollum repository. Redirects are automatically added after page renames. They may also be added manually by adding entries to the YAML file directly. The format is a straightforward hash with format old_path: new_path:

---
Home.old.md: Home.md
subdir/Home.md: Home.md
tobemoved.md: wastobemoved.md

# YAML FrontMatter

https://github.com/gollum/gollum/wiki/5.0-release-notes#metadata-yaml-frontmatter

---
key: value
title: see Custom titles
display_metadata: false
header_enum: see Header counting
---


# Rest of the document here