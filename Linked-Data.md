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

1. example 2..

        Code 2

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