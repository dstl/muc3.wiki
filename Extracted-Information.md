## Events
These are [schema.org Actions](http://schema.org/Action):

* [Bombing/Explosion](http://dstl.github.io/muc3/events/explosion.rdf)
* [Kidnapping](http://dstl.github.io/muc3/events/kidnap.rdf)

Each event is a sentence extracted from the corpus. The URI is the document URL concatenated with the offset of the start of the sentence in the text. The text of the sentence itself is the the **description** property. The **name** property is an event category from [the GTD Cookbook](https://www.start.umd.edu/gtd/downloads/Codebook.pdf). An **rdfs:member** property links each event to its containing document.