We are all used to UNIX style path notations A/B/C, e.g. grandparent/parent/child. I call this a big endian path notation.

I like putting some fraction of my path in places like my Emacs mode line, or in my shell prompt. Usually truncated so that it isn't too long. So, it might look like ~/lib or .../foo/lib.

Eventually I figured out that this often put the stuff that I was most interested in, the leaf name, and an indeterminate position. Even if I highlighted it it could be hard to find.

So I therefore started inverting things.  Instead of big endian A/B/C grandparent/parent/child I started writing things in little endian notation, with the leaf first C\B\A child\parent\grandparent.  

Note that I use backslash \ as the path separator for little endian paths, because it looks like the opposite to the slash / separator for big endian path.

Unfortunately, using backslash \ as a path separator creates problems related to C syntax escape characters. Well nothing is perfect.


Some systems use > as a path separator.  E.g. A > B > C, grandparent > parent > child.  E.g. Microsoft, typically when there discussing GUI dialogues. As far as I know MS does not use this in their file system

Once again 
* big endian: A > B > C, grandparent > parent > child
* little endian: C < B < A, child < parent < grandparent

At least > and < are not escape characters in C strings. Although unfortunately they're not accepted or handled klugily by many wikis.


When /\ or <> are not accepted, I sometimes resort to kludges like :- and -:.  But even these are not accepted everywhere. For example, in the GitHub wiki these characters are deleted from page names when creating the URL.  I do not yet have a convention to indicate big endian versus little endian path notation that survives in many wikis.







