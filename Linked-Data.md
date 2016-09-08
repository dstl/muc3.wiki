This page lists sources of linked data relevant to the MUC-3 dataset.

### [DBpedia SPARQL endpoint](http://dbpedia.org/sparql):

1. Get people in the Wikipedia [Columbian drug traffickers](https://en.wikipedia.org/wiki/Category:Colombian_drug_traffickers) category. The query returns each person's **DBpedia URI**, **name** and **abstract**. If there is an equivalent **Wikidata URI**, then it gets that too...

        select distinct ?person ?name ?abstract ?wikidata WHERE {
        
          ?person dct:subject dbc:Colombian_drug_traffickers.
          ?person rdfs:label ?name.
          ?person dbo:abstract ?abstract.

          OPTIONAL {   
            ?person owl:sameAs ?wikidata.
            FILTER (regex(str(?wikidata), 'wikidata.org'))
          }
        
          FILTER ( LANGMATCHES(LANG(?name), "en") && LANGMATCHES(LANG(?abstract), "en") )
        }

1. Asking for the same entities again, but this time with alternative names for the people in the category (exploiting Wikipedia's "redirect" pages): 

        CONSTRUCT {
          ?person rdf:type schema:Person;
                  schema:name ?name;
                  schema:alternateName ?alternateName.
        }
        WHERE {
          ?person dct:subject dbc:Colombian_drug_traffickers;
                  rdf:type dbo:Person;
                  rdfs:label ?name.
       
          ?otherPage dbo:wikiPageRedirects ?person;
                     rdfs:label ?alternateName.

          FILTER ( LANGMATCHES(LANG(?name), "en") ).
          FILTER ( LANGMATCHES(LANG(?alternateName), "en") ).
        }
[_RDF/XML_](http://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&query=CONSTRUCT+%7B%0D%0A%0D%0A++%3Fperson+rdf%3Atype+schema%3APerson%3B%0D%0A++++++++++schema%3Aname+%3Fname%3B%0D%0A++++++++++schema%3AalternateName+%3FalternateName.%0D%0A%7D%0D%0AWHERE+%7B%0D%0A%0D%0A++%3Fperson+dct%3Asubject+dbc%3AColombian_drug_traffickers%3B%0D%0A++++++++++rdf%3Atype+dbo%3APerson%3B%0D%0A++++++++++rdfs%3Alabel+%3Fname.%0D%0A+%0D%0A++%3FotherPage+dbo%3AwikiPageRedirects+%3Fperson%3B%0D%0A+++++++++++++rdfs%3Alabel+%3FalternateName.%0D%0A%0D%0A++FILTER+%28+LANGMATCHES%28LANG%28%3Fname%29%2C+%22en%22%29+%29.%0D%0A++FILTER+%28+LANGMATCHES%28LANG%28%3FalternateName%29%2C+%22en%22%29+%29.%0D%0A%7D&format=application%2Frdf%2Bxml&CXML_redir_for_subjs=121&CXML_redir_for_hrefs=&timeout=30000&debug=on)

### [FactForge SPARQL endpoint](http://factforge.net/sparql):

1. Terrorist incidents...

        PREFIX fb: <http://rdf.freebase.com/ns/>
        PREFIX ff: <http://factforge.net/>
        
        SELECT distinct ?event ?label
        WHERE {
            ?event rdf:type fb:base.terrorism.topic.
            ?event rdf:type fb:time.event.
            ?event rdfs:label|ff:preferredLabel  ?label
        }

Not very many, and mostly from DBpedia - but there are some relevant to MUC-3 (such as [Avianca Flight 203](http://dbpedia.org/page/Avianca_Flight_203))