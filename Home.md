Welcome to the PseudoHikiParser wiki!

## About PseudoHikiParser

PseudoHikiParser is a converter of texts written in a [Hiki](http://hikiwiki.org/en/) like notation, into html or other formats. 

Currently, only a limited range of notations can be converted into HTML4.

I am writing this tool with following objectives in mind,

* add some additional features that doesn't exist in the original Hiki
 * make the notation more line oriented
 * allow to assign ids to elements such as headings
* support several formats other than HTML
 * The visitor pattern is adopted for the implementation, so you only have to add a visitor class to support a certain format.

And, it would not be compatible with the original Hiki notation.

## License
I haven't yet decided the terms and conditions for the reuse and redistribution, but consider adopting a dual-licensed style. And one of them will be BSD 2-clause license or MIT license.
