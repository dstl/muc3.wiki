This page lists sources of linked data relevant to the MUC-3 dataset.

### From the [DBpedia SPARQL endpoint](http://dbpedia.org/sparql):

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