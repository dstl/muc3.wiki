[RDFa](https://rdfa.info/) allows semantic markup of HTML pages to be extracted as RDF triples and linked to an OWL/RDF knowledge base. See an example of how this might be used with the MUC-3 corpus [here](http://dstl.github.io/muc3/rdfa.html).

## RDFa and XHTML

There is an **XHTML+RDFa** schema covering the embedding of RDFa markup in XHTML documents. This must be referenced in a _DOCTYPE_ declaration for the document to be valid XHTML. See the [RDFa demo](http://dstl.github.io/muc3/rdfa.html) page for an example of how to do this. The W3C [Markup Validation Service](https://validator.w3.org/) can be used to check the validity of HTML and XHTML.

RDFa is expressed as attributes on XHTML elements, which may mean introducing a new element inside a _span_ (that isn’t intended to be displayed) to add in an extra relationship. To be valid XHTML+RDFa, this element must be from the set of [“inline” elements in the XHTML standard](http://www.w3.org/2010/04/xhtml10-strict.html) – which means you can't use _meta_ or _link_ and are left with using (or misusing) the _object_ element as the best candidate.

## RDFa and KML

You can add RDFa markup to [KML](https://en.wikipedia.org/wiki/Keyhole_Markup_Language). For example, [this KML file](http://dstl.github.io/muc3/kml/velez.kml) has a guess at the coordinates of where Senator Velez was kidnapped (as described in [TST1-MUC3-0080](http://dstl.github.io/muc3/tst1/TST1-MUC3-0080.xhtml)). It includes RDFa markup that can be extracted, using [RDF Translator](http://rdf-translator.appspot.com/) say, to give this [result](http://rdf-translator.appspot.com/convert/rdfa/pretty-xml/http%3A%2F%2Fdstl.github.io%2Fmuc3%2Fkml%2Fvelez.kml).

## RDFa and SVG
You can add RDFa markup to [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). For example, this [ELN flag](http://dstl.github.io/muc3/organizations/Flag_of_ELN.svg) includes RDFa markup that can be extracted, using [RDF Translator](http://rdf-translator.appspot.com/) say, to give this [result](http://rdf-translator.appspot.com/convert/rdfa/pretty-xml/http%3A%2F%2Fdstl.github.io%2Fmuc3%2Forganizations%2FFlag_of_ELN.svg).

## Notes
* The [RDFa Core Initial Context](http://www.w3.org/2011/rdfa-context/rdfa-1.1) is a list of namespace prefixes that can be used without having to define them in your document.
