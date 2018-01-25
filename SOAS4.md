# OAS EXTENSION PROPERTIES FOR SEMANTIC ANNOTATIONS

## See also

* http://www.intelligence.tuc.gr/%7Epetrakis/publications/SOAS4.pdf
* https://github.com/koumoul-dev/soas

|Property|Applies to|Description|
|---|---|---|
x-refersTo|Schema Object & Parameter Object|It specifies the concept in a semantic model that best describes an OAS element.
x-kindOf|Schema Object|It specifies a specialization that exists between an OAS element and a concept in a semantic model. The property is mainly used to declare that a concept in a semantic model is too generic to describe the specified model, whereas a more specific subtype (if existed) should be considered more appropriate.
x-mapsTo|Schema Object & Parameter Object|It indicates that an OAS element is semantically similar with another OAS element.
x-collectionOn|Schema Object|It indicates that a model describes a collection over a specific property.
x-onResource|Tag Object|It denotes that the specific Tag Object refers to a resource described by a Schema Object.
x-operationType|Operation Object|The property is used providing semantic information on the type of operation. The subtypes of the Action concept in the Schema.org vocabulary can be used as values of the property