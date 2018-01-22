## Events
These are [schema.org Actions](http://schema.org/Action):

* [Bombing/Explosion](http://dstl.github.io/muc3/events/explosion.rdf)
* [Kidnapping](http://dstl.github.io/muc3/events/kidnap.rdf)
* [Assassination](http://dstl.github.io/muc3/events/assassination.rdf)

Each event is a sentence extracted from the corpus. The URI is the document URL concatenated with the offset of the start of the sentence in the text. The text of the sentence itself is the the **description** property. The **name** property is an event category from [the GTD Cookbook](https://www.start.umd.edu/gtd/downloads/Codebook.pdf). An **rdfs:member** property links each event to its containing document.

## Organizations
These are [schema.org Organizations](http://schema.org/Organization), with **rdfs:member** properties linking each to documents in which the organization is mentioned:

* [Drug Traffickers](http://dstl.github.io/muc3/organizations/drug-org.rdf) - Medellin Cartel, Cali Cartel, and The Extraditables.
* [CNG](http://dstl.github.io/muc3/organizations/cgsb.rdf) - The [Simón Bolívar Guerrilla Coordinating Board](https://en.wikipedia.org/wiki/Sim%C3%B3n_Bol%C3%ADvar_Guerrilla_Coordinating_Board) and its members.
* [FMLN](http://dstl.github.io/muc3/organizations/fmln.rdf) - The [Farabundo Martí National Liberation Front](https://en.wikipedia.org/wiki/Farabundo_Mart%C3%AD_National_Liberation_Front).

## Dates and Times
* [Dates](http://dstl.github.io/muc3/events/dates.rdf) represented as the **startTime** property of a [schema.org Action](http://schema.org/Action). The URI for each Action is constructed from the document URL and sentence offset as above. These dates should therefore automatically link to the events extracted above if they come from the same sentence.

* [Datetimes](http://dstl.github.io/muc3/temporal/datetimes.rdf) as **rdfs:member** properties on the sentences that mention them (which in turn are linked by **rdfs:member** to the documents containing them). The sentence URI's are constructed from document URL and offset (as for events and dates above).

## People
The [named entity lists][NLP Resources] include mentions of people, and names of people.

## To do...
It is desirable that information extracted by different processes at different times should be capable of being fused. This is achieved above (for events and dates) by making a sentence an Action in both cases, then fusing on the URI of the action (sentence). Is there a better way? Should there be an ontology for the document text (which would include a "sentence" type)?