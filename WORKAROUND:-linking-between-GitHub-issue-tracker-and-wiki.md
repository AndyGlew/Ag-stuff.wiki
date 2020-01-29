The GitHub wiki tracker does not understand wiki syntax, such as 
[[WORKAROUND: linking between GitHub issue tracker and wiki]]
to to link from the GitHub which tracker to wiki pages in the same repo.

(Let alone using some sort of Wiki Federation shortcut.)

Such links must use HTML \<A> constructs, or possibly just the absolute URL. E.g. https://github.com/AndyGlew/Ag-stuff/wiki/WORKAROUND%3A-linking-between-GitHub-issue-tracker-and-wiki

It is nice to use a relative URL, either inline or inside the \<A href=" link target">

Linking from the wiki back to the issue tracker
 * https://github.com/AndyGlew/Ag-stuff/issues/1
or 
* <A href="../issues/1"> issue #1</A>
   * \<A href="../issues/1"> issue #1</A>


Relative URLs are nice because they have the potential for you to clone your wiki, your project code repository, and possibly also the issue tracker. Although I'm not sure that you can clone the issue tracker. And it sucks that these are independent repositories. It sucks that git does not understand partial checkouts. But then again, I haven't found a DVCS the does so, since BZR, while centralized VCS like SVN and CVS and even RCS make partial checkouts more pleasant. [[Anecdote: bitched to Linus about partial checkouts in git]]
