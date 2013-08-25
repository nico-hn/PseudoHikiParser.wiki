Welcome to the PseudoHikiParser wiki!

## About PseudoHikiParser

PseudoHikiParser is a converter of texts written in a [Hiki](http://hikiwiki.org/en/) like notation, into html or other formats. 

Currently, only a limited range of notations can be converted into HTML4 or XHTML1.0.

I am writing this tool with following objectives in mind,

* provide some additional features that do not exist in the original Hiki notation
 * make the notation more line oriented
 * allow to assign ids to elements such as headings
* support several formats other than HTML
 * The visitor pattern is adopted for the implementation, so you only have to add a visitor class to support a certain format.

And, it would not be compatible with the original Hiki notation.

### Sample
[a sample text](https://github.com/hashimoto-naoki/PseudoHikiParser/blob/develop/samples/wikipage.txt) in Hiki notation and [a result of conversion](http://htmlpreview.github.com/?https://github.com/hashimoto-naoki/PseudoHikiParser/blob/develop/samples/wikipage.html)

## License
I haven't yet decided the terms and conditions for the reuse and redistribution, but consider adopting a dual-licensed style. And one of them will be BSD 2-clause license or MIT license.

## Development status of features from the original [Hiki notation](http://hikiwiki.org/en/TextFormattingRules.html)

* Paragraphs - Usable
* Links
 * WikiNames - Not supported (and would never be)
 * Linking to other Wiki pages - Not supported as well
 * Linking to an arbitrary URL - Maybe usable
* Preformatted text - Usable
* Text decoration - Partly supported
 * Currently, there is no means of escaping tags for inline decorations.
 * The notation with backquote tags(``) for inline literals is not supported.
* Headings - Usable
* Horizontal lines - Usable
* Lists - Usable
* Quotations - Usable
* Definitions - Usable
* Tables - Usable
* Comments - Usable
* Plugins - Not supported (and will not be compatible with the original one)

## Additional Features
### Already Implemented
#### Assigning ids
If you add [name_of_id], just after the marks that denote heading or list type items, it becomes the id attribute of resulting html elements. Below is an example.

```
!![heading_id]heading

*[list_id]list
```
will be rendered as

```html
<div class="section h2">
<h2 id="HEADING_ID">heading
</h2>
<ul>
<li id="LIST_ID">list
</li>
</ul>
<!-- end of section h2 -->
</div>
```

### Partly Implemented
#### A visitor that removes markups and returns plain texts
The visitor, [PlainTextFormat](https://github.com/hashimoto-naoki/PseudoHikiParser/blob/develop/lib/pseudohiki/plaintextformat.rb) is currently available only in the [develop branch](https://github.com/hashimoto-naoki/PseudoHikiParser/tree/develop). Below are examples

```
:tel:03-xxxx-xxxx
::03-yyyy-yyyy
:fax:03-xxxx-xxxx
```
will be rendered as

```
tel:	03-xxxx-xxxx
	03-yyyy-yyyy
fax:	03-xxxx-xxxx
```

And

```
||cell 1-1||>>cell 1-2,3,4||cell 1-5
||cell 2-1||^>cell 2-2,3 3-2,3||cell 2-4||cell 2-5
||cell 3-1||cell 3-4||cell 3-5
||cell 4-1||cell 4-2||cell 4-3||cell 4-4||cell 4-5
```
will be rendered as

```
cell 1-1	cell 1-2,3,4	==	==	cell 1-5
cell 2-1	cell 2-2,3 3-2,3	==	cell 2-4	cell 2-5
cell 3-1	||	||	cell 3-4	cell 3-5
cell 4-1	cell 4-2	cell 4-3	cell 4-4	cell 4-5
```
#### A visitor for HTML5
The visitor, [Xhtml5Format](https://github.com/hashimoto-naoki/PseudoHikiParser/blob/develop/lib/pseudohiki/htmlformat.rb#L227) is currently available only in the [develop branch](https://github.com/hashimoto-naoki/PseudoHikiParser/tree/develop).


### Not Implemented Yet

