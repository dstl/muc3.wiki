[RDFa](https://rdfa.info/) allows semantic markup of HTML pages to be extracted as RDF triples and linked to an OWL/RDF knowledge base. See an example of how this might be used with the MUC-3 corpus [here](http://dstl.github.io/muc3/demo.html).

## RDFa and KML

You can add RDFa markup to KML. For example, [this KML file](http://dstl.github.io/muc3/kml/velez.kml) has a guess at the coordinates of where Senator Velez was kidnapped (as described in [TST1-MUC3-0080](http://dstl.github.io/muc3/tst1/TST1-MUC3-0080.xhtml)). It includes RDFa markup that can be extracted, using [RDF Translator](http://rdf-translator.appspot.com/) say, to give this [result](http://rdf-translator.appspot.com/convert/rdfa/pretty-xml/http%3A%2F%2Fdstl.github.io%2Fmuc3%2Fkml%2Fvelez.kml).