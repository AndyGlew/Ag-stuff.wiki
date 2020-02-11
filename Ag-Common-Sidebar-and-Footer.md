
## Common Wiki Stuff: _Sidebar and _Footer

I (try to) use similar, possibly identical, sidebars and footers in several of my GitHub wikis.
(And I will probably try to share other support stuff, as I find out what other support stuff the GitHub wiki uses.)

> What I really want is an iframe mechanism to view my GitHub wiki pages, so I can have my tools at hand, strip out the Github clutter, without forcing my preferences on others. (Like I used to have in other wikis.)

Unfortunately, the GitHub wikis do not have transclusion AFAICT, neither locally nor across wikis. So I cannot arrange for all of these GitHub wikis' sidebars to point to the same source.

I therefore replicate by copying. I provide a link to this [[Ag Common Sidebar and Footer]] page in my [Ag-stuff](https://github.com/AndyGlew/Ag-stuff/wiki), at the top of each sidebar and footer.

(TBD: eventually, scripts to automatically do this copying, although not in real time if I cannot tweak the GH wiki. This should be an example of the [[link/cache/update protocol]].)

## Where used
Edit links for sidebar and footer
| Where | Sidebar | Footer |
|-------|---------|--------|
| Ag-stuff | [_Sidebar](https://github.com/AndyGlew/Ag-stuff/wiki/_Sidebar/_edit) | [_Footer](https://github.com/AndyGlew/Ag-stuff/wiki/_Footer/_edit) |
| Ri5-stuff | [_Sidebar](https://github.com/AndyGlew/Ri5-stuff/wiki/_Sidebar/_edit) | [_Footer](https://github.com/AndyGlew/Ri5-stuff/wiki/_Footer/_edit) |
| comp-arch.net | [_Sidebar](https://github.com/AndyGlew/comp-arch.net/wiki/_Sidebar/_edit) | [_Footer](https://github.com/AndyGlew/comp-arch.net/wiki/_Footer/_edit) |


### _Sidebar

* Here is an example of the common sidebar content,
  * although for practical reasons the actual [_Sidebar](_Sidebar/_edit) content is authoritative:

>| <em>[This repo](..)</em> |
>|---|
>| [wiki](Home)           |
>| [TOC](TOC---Table-of-Contents) |
>| [repo](..) | 
>| <em><b>GH abs</b></em> |
>| [Ag](https://github.com/AndyGlew/Ag-stuff/wiki) [...](https://github.com/AndyGlew/Ag-stuff/wiki/Ag-links)| 
>| [Ri5](https://github.com/AndyGlew/Ri5-stuff/wiki) [...](https://github.com/AndyGlew/Ag-stuff/wiki/Ri5-links)|
>| [ca.n](https://github.com/AndyGlew/comp-arch.net/wiki) [...](https://github.com/AndyGlew/Ag-stuff/wiki/Comp-Arch-links)|
>| <em><b>[Common Sidebar](https://github.com/AndyGlew/Ag-stuff/wiki/Ag-Common-Sidebar-and-Footer)</b></em> |

### _Footer

Here is the common footer content (remove the > block quotes that set it apart):
* Here is an example of the common footer content,
  * although for practical reasons the actual [_Footer](_Footer/_edit) content is authoritative:
>Ag-stuff wiki common footer: Jump to:
>| This wiki (+repo?)     | [wiki](Home)           | [TOC](TOC---Table-of-Contents) | [repo](..) | 
>| -------------|-------------| -----|---|
>| Ag-stuff absolute      | [wiki](https://github.com/AndyGlew/Ag-stuff/wiki) | [TOC](https://github.com/AndyGlew/Ag-stuff/wiki/TOC---Table-of-Contents) | [repo](https://github.com/AndyGlew/Ag-stuff/wiki) |
>| Ri5-stuff absolute      | [wiki](https://github.com/AndyGlew/Ri5-stuff/wiki) | [TOC](https://github.com/AndyGlew/Ri5-stuff/wiki/TOC---Table-of-Contents) | [repo](https://github.com/AndyGlew/Ri5-stuff/wiki) |
</ul>


## Problems

Annoying:
* the \[[ name | link ]] syntax does not work in tables, because of the |
* so must use the \[name](link) syntax
  * unfortunately, the \[name](link) syntax does not color non-existent links
    * TBD: try to color \[name](link) syntax links when they do not exist

For example:
~~~
* using \[[..]]: [[this is a link to a page that should not exist]]
* using \[[..|..]: [[this is a link to a page that should not exist|bad link]]
* using \[](): [this is a link to a page that should not exist](bad link)
~~~

* using \[[..]]: [[this is a link to a page that should not exist]]
* using \[[..|..]: [[this is a link to a page that should not exist|bad link]]
* using \[](): [this is a link to a page that should not exist](bad link)

Wait, it may be not quite what I thought: the _Sidebar and _Footer may be in a different syntax, e.g. AsciiDoc rather than Markdown.
Same problem: I would like links to pages that do not exist to be distinguished.


