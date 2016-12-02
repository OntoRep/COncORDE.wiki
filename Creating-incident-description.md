
COncORDE incident ontology provides basic concepts for defining incident that can be refined with the vocabulary provided by EDXL. 

#Working with RDF, defining a new resource

The actual data modelled with the COncORDE semantic model is composed of individuals of the concepts defined in the ontology. This means that when some new data is added, new individuals of information is added to the RDF database. The data in RDF is in graph format, individuals are nodes that are liked by various properties defined in the ontology. Resources are automatically defined as edxl resources so we can use edxl vocabulary to define details of the resource.

    :NewResourceName a con:Resource;
      edxl:category edxl:Required,edxl:Personnel;
      edxl: specialInstructions “Describe here the special instrcutions for the resources”.

The language used in previous example is Turtle/RDF and is a language for creating complex structural data combining several individuals. We can study the data structure in tools like Converter. However before that we need to give the namespaces (base URI) for our new concepts. One for concorde ontology, antother for the EDXL vocabulary, and one for our new dataset. Ideally URI should be also an URL so that you can find the ontology/vocabulary description using it.  

    @prefix edxl: <http://w3id.org/concorde/ontology/EDXL#> . 
    @prefix edxl: <http://w3id.org/concorde/ontology/EDXL#> .
    @prefix : <http://example.org/mydata#> .
      :NewResourceName a edxl:Resource;
      edxl:category edxl:Required, edxl:Personnel;
      edxl:specialInstructions “Describe here the special instrcutions for the resources”.

#Defining a new incident with required resources

An incident description (here named as <Incident-2016-1000>) is a subclass of Incident class. Using RDF/Turtle language this can be expressed as: 

    <Incident-2016-1000> a con:Incident;
       rdfs:label "Incident-2016-1000";
       geo:location [ geo:lat 64.00000 ; geo:long 25.00000 ]
       time:hasBeginning [time:inXSDDateTime"2016-02-09T12:02:00Z"^^xsd:dateTime];
       edxl:category edxl:Extreme;
       rdfs:comment "An example incident showing how timing an location"@en.

Temporal and spatial information can be defined with [owl time](https://www.w3.org/TR/owl-time/) and geo ontologies.

