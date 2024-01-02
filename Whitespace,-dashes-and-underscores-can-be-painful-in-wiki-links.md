This page, [[Whitespace, dashes and underscores can be painful in wiki links]]
is a special case of the general issue [[Special characters can be painful in wiki links]].

One doesn't normally think of  the blank space character,  -hyphen, or _underscore  as being "special characters" -  yet  their handling is often  painful,  even when working in a single wiki, but especially when moving wiki text between different wiki implementations.

The problems  start with the handling of  white space,  and how it interacts with the handling of -hyphens and  _underscores.

[[_TOC_]]

## Implicit wiki links are the biggest problem but not the only problem

Many of the problems described here relate to  implicit wiki links, like `[[descriptive text]]`  in Markdown or MediaWiki, where the  page slug of the URL is computed as a function of the descriptive text.

There are fewer problems when there are explicit wiki links, but nevertheless  some arise.

## Background

For whitespace, let us limit  ourselves to  the ASCII space character, {U+0020}.
* I am willing to  concede that putting  the ASCII tab  character  in a page title is sufficiently special.  
* Similarly other ASCII whitespace,  and furthermore UNICODE whitespace, breaking and non-breaking spaces, joiners, etc.)


For  hyphens and dashes,  let us limit ourselves to the ASCII -hyphen character, aka  UNICODE HYPHEN-MINUS {U+002D}.  
* for the moment we will ignore  other flavors of  hyphens and dashes, like HYPHEN{U+2010} and the many flavors of unicode dash, such as En-dash {U+2012}, Em-dash {U+2013}, 2- and 3- em dash, etc.
* ignore also breaking, non-breaking, soft optional hyphenation points
*  but even in strict ASCII people often  distinguish  hyphens from dashes
**  e.g. hyphenated-words haver no spaces  between the hyphens and surrounding words
** e.g.  dashes may be indicated by conventions such as  spaces around the hypen " - ",  by doubling up "--", or by both combined

_Underscores don't have quite so many issues, do they?

Ward Cunningham's original wiki  only ever linked to CamelCasePageTitles,  and therefore bypassed the issue of blank space (and -hyphens, and _underscores).  The original wiki was largely oriented towards SmalltalkProgrammers who typically use CamelCase, and the early object-oriented  and agile communities who tended to  do the same..

For a slightly wider programming community, you have to handle things like lisp-symbols-with-hyphens and  and programming conventions that use_underscores_as_separator or Use_Underscores_with_Capitalization.

But if you are going to use a wiki for discussions  beyond programming, you have to handle  spaces and -hyphens
*  not to mention the other ordinary ASCII special characters that are often maltreated by wiki software, like ?!:#@&<> -- but that is for the general issue [[Special characters can be painful in wiki links]].

##  White space handling is sometimes the root of this evil

The problem is that blank spaces  are often not allowed to be represented in raw URLs. (Nor are  many other ASCII  special characters.) See [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986) for an incomplete list of reserved and unreserved characters allowed or not allowed in URIs.

When  an implicit wiki link like `[[wiki page name for a topic]]`  is used to compute a [[URL page slug]],  the blank spaces must be specially handled.

For example, [Percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding) can be used, giving wiki%20page%20name%20for%20a%20topic
* of course, ASCII %percent  itself must be  percent encoded as %25,  if it is to be preserved
* as can any other special characters.
** e.g. `[[B=0 or A/B < 50% is bad!]]` --> B%3D0%20or%20A%2FBB%20%3C%2050%25%20is%20bad%21

But percent encoding decreases readability and editability. Even just %-encoding spaces and %percent signs makes things harder to read, and full percent encoding  frequently produces almost unreadable URIs.

Because [[URL readability should not matter, but nevertheless it often does]]
many wikis tried to create  more readable ways of handling blank spaces.

E.g. they mapped blank space to -hyphen or _underscore, 2 of the 4 unreserved ASCII characters.  

But people also want to  wiki page names to contain  _underscores and  -hyphens or  -dashes (via conventions  as mentioned above). And they may not  want those characters to be percent encoded or otherwise.

Unfortunately many wikis,  like the GitLab and GitHub wikis, perform ambiguous, lossy, non-round-trip-able encoding.
* e.g. they may map space to -hyphen  or _underscore
** but often they  do not subsequently encode original -hyphen  or _underscore
* they may trim (delete)  all white space  at the beginning or end of the page name
* they may or may not compress multiple  adjacent  spaces to a single space
** e.g.  when they compute the original page slug
* when they try to reverse the mapping, computing a page name from  the encoded page slug,
** they may map all -hyphens to spaces
** they may re-do adjacent space compression

These transformations are lossy, if  hyphens or underscores are not themselves reversibly encoded.

## Ranting on and on about  problems I have seen with the wiki mappings

NOTE:  this rent is generic to 
[[Special characters can be painful in wiki links]]
and not specific to
[[Whitespace, dashes and underscores can be painful in wiki links]]
except that white space  handling in wiki implicit links and page names often introduces
leading and trailing white space  elimination and adjacent  white space  compression,
exacerbating the problems.

E.g.  implicit links such as `[[Smith-Jones]]`  may become page names such as `Smith Jones`,  losing the hyphenation that you might want to use to distinguish it from the un-hyphentated family name. 

E.g.  somewhat contrived `[[Smith-Jones or Smith Jones --  hyphenated or not?]]`
may become `Smith_Jones_or_Smith Jones_hyphenated_or_not`.

E.g. page names  that begin with the blank substitute character like `[[--options in GNU getopts]]`  may be transformed into inaccurate irrelevance `options in GNU getopts`. 
* This --dash  example is not so contrived --  I have had to rename  such pages things like `[[--double dash options]]`.
* But  they furthermore arrived when you  want to put mathematical expressions in page titles.

Such transformations as are done by GitLab and GitHub wiki  do not round-trip: e.g.  The text of an implicit link  used to compute a  URL page slug and then a page name cannot be transformed to produce the original text of such an implicit link.

Worse, they may  not immediately converge:
* Original implicit link: `[[Smith-Jones or Smith Jones --  hyphenated or not?]]`
* URL page slug `Smith-Jones-or-Smith-Jones----hyphenated-or-not`
* Page title: `Smith Jones or Smith Jones hyphenated or not`
* 2nd iteration: `Smith-Jones-or-Smith-Jones---hyphenated-or-not`
* 3rd iteration: `Smith-Jones-or-Smith-Jones--hyphenated-or-not`
* 4th iteration: `Smith-Jones-or-Smith-Jones-hyphenated-or-not`
Yes! I truly have seen implementations that remove 1  from any set of adjacent hyphens.  Or  reduce the number of adjacent hyphens from N to to ceil(N/2).

This sometimes provides unpleasant behavior
* such as allowing you to create a new page  for an implicit link via the wiki webpage editor
* but the  wiki page you say is not linked to the original link
* or a subsequent edit cycle may produce a broken link.

Similarly, you might copy/paste  the page slug from the URL, or  the contents of the web browser address bar, or the page name displayed by the wiki, or ...  and use it to create either an implicit  wiki link,  and they may not succeed. At the very least it could be a hassle to have to undo  something like %-encoding mapping  particularly some but not all of the special characters have been percent encoded.

Hassles!

Of course,  using  explicit wiki links  should solve such issues
* like Markdown `[]()`, i.e. `[ descriptive text ](slug)`
* or  MediaWiki `[[link| descriptive text ]]`
__should__  Solve such issues.  
*  Except that often the  wiki engine  performs transformations even on the explicit link or slug.

Sometimes these transformations  might not been necessary on the original system was created, but when the system was ported, 
* e.g. from Linux to Windows or vice versa,  with different  characters supported in the file names
* e.g.  between different web server facilities
such mapping even on the "explicit" link or slug may become necessary.

Let alone  when you do things like moving  a file system  directory tree containing wiki pages  between systems with different filename restrictions, and when you  automatically create wiki pages that access such files.

Overall, there are several different strings related to object names here:
* the implicit `[[ descriptive text ]]`,  usually what was originally written by the  author
* the file name in which the wiki page is stored, if you are using a [[file based wiki]]
* the URL page slug  computed from the implicit link
**  whatever appears in the address bar
* the wiki page title for a new page created for an implicit link
* whatever gets placed in an explicit link `[  descriptive text ](slug-or-link)`
* whatever you get by copy/pasting any of the above

While you may start by computing the page slug and the wiki page title from the implicit link,
* often  you may copy/paste,  and manually or automatically create a new implicit link from the page slug or wiki page title
* or the filenames may be used  by tools to create  implicit or explicit wiki links

## Why did I write this?

Why did I write this?

Surely it is obvious to anybody who  thinks about it.

But nevertheless, so many wikis 
* restrict the sorts of pages that can be created via implicit links
* but also  cause problems when  directory trees of wiki files are moved

I guess I'm just ranting and  moaning.

And partially explaining why I'm considering using [[unicode lookalike special characters in wikis]]

## Design goals for special characters in wikis

*  it should be possible to display all characters in the wiki content without too much hassle

*  it should be possible to display all characters in wiki links without too much hassle

*  it should be possible to display all characters in an implicit wiki link, and to compute the new wiki page title and page slugs from this display text
**  Ideally this computation or mapping should not be lossy, should be reversible, round-trip-able, and stable
**  modulo issues which might require many to one mappings,  such as portability between  filesystems or  Web server environments

* moving content between different wikis is always going to require  syntax changes
**  but it sure would be nice if  implicit links still worked,  no matter what the surrounding syntax was,  whether double bracket `[[ implicit link text]]` or  single bracket `[implicit link text]`
**  this may be too much to ask

*  if look-alike Unicode characters are used, it should be possible to search using  either  or both of the ASCII or unicode look-alikes

*  it should be possible to create implicit wiki text links for anything that you are likely to want to put in a page name, section heading or the like
** `[[ ordinary phrases ]]`
** `[[ mathematical expressions like A/B > 10 ]]`
** `[[ email addresses like user@server.com ]]`
** `[[ Q & A ]]`
*** `[[ Q: is this a good idea? ]]`

i.e. I want  it to be natural for the  author to write and edit, and for the user to read.

I would like to minimize the number of times you need to change the name of the page topic in order to make it more compatible with the wiki software.





## TBD

Much of the above should be refactored into a generic page [[Special characters can be painful in wiki links]].









