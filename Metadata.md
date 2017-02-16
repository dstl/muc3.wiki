Each document in the corpus contains Dublin Core metadata elements. These have been collected as RDF triples to create a [corpus metadata document](http://dstl.github.io/muc3/metadata/documents.rdf) using the [DCMI schema] (http://dublincore.org/documents/2012/06/14/dcmi-terms/).

The [coverage location](http://dstl.github.io/muc3/metadata/coverage-geo.rdf) RDF links DC coverage fields to locations. The locations are places from DBpedia, with WGS84 latitude and longitude properties. The DC coverage fields are added to the relevant locations as additional **rdfs:label** properties.

The [publisher](http://dstl.github.io/muc3/metadata/publisher.rdf) RDF links DC publisher fields to the publishing agency extracted from the header text.