
COncORDE incident ontology provides basic concepts for defining incident that can be refined with the vocabulary provided by EDXL. 

##Defining a new resource

The actual data modelled with the COncORDE semantic model is composed of individuals of the concepts defined in the ontology. This means that when some new data is added, new individuals of information is added to the RDF database. The data in RDF is in graph format, individuals are nodes that are liked by various properties defined in the ontology. Resources are automatically defined as edxl resources so we can use edxl vocabulary to define details of the resource.

    :NewResourceName a con:Resource;
      edxl:category edxl:Required,edxl:Personnel;
      edxl: specialInstructions “Describe here the special instrcutions for the resources”.

The language used in previous example is Turtle/RDF and is a language for creating complex structural data combining several individuals. We can study the data structure in tools like Converter. However before that we need to give the namespaces (base URI) for our new concepts. One for concorde ontology, antother for the EDXL vocabulary, and one for our new dataset. Ideally URI should be also an URL so that you can find the ontology/vocabulary description using it. This kind of use of combined vocabularies in your data descriptions is one of the core ideas of RDF and helps you to reuse existing standard vocabularies instead of creating your own. The drawback is that you have to be careful about what is the correct vocabulary for each class or property in your desription. Fortunately this is usually hidden from the user by tools such as input forms on web page or application.

    @prefix con: <http://w3id.org/concorde/ontology/concorde#> . 
    @prefix edxl: <http://w3id.org/concorde/ontology/EDXL#> .
    @prefix : <http://example.org/mydata#> .
      :NewResourceName a con:Resource;
      edxl:category edxl:Required, edxl:Personnel;
      edxl:specialInstructions “Describe here the special instrcutions for the resources”.

![RDF example](https://raw.githubusercontent.com/OntoRep/COncORDE/master/Example1.gif)

This shows the nature of a RDF model. It consists of separate nodes linked together. The nodes are identified by their URI and can be in separate documents in separate RDF stores. Turtle just provides a nice view to show this structure and is one of the possible textual serialisations. The others being RDF/XML:

    <?xml version="1.0" encoding="utf-8" ?>
    <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
      xmlns:con="http://w3id.org/concorde/ontology/concorde#"
      xmlns:edxl="http://w3id.org/concorde/ontology/EDXL#">
      <rdf:Description rdf:about="http://example.org/mydata#NewResourceName">
      <rdf:type rdf:resource="http://w3id.org/concorde/ontology/concorde#Resource"/>
      <edxl:category rdf:resource="http://w3id.org/concorde/ontology/EDXL#Required"/>
      <edxl:category rdf:resource="http://w3id.org/concorde/ontology/EDXL#Personnel"/>
      <edxl:specialInstructions xml:lang="en">Describe here the special instrcutions for the   
         resources</edxl:specialInstructions>
      </rdf:Description>
    </rdf:RDF>

Or JSON-LD. The example after some tidying up as JSON-LD:
    { "@context": {
          "con":"http://w3id.org/concorde/ontology/concorde#",
          "edxl":"http://w3id.org/concorde/ontology/EDXL#"},
      "@id": "http://example.org/mydata#NewResourceName",
      "@type": "con:Resource",
      "edxl:category": [
        {"@id": "edxl:Required"},
        {"@id": "edxl:Personnel"} ],
      "edxl:specialInstructions": {
      "@language": "en",
      "@value": "Describe here the special instrcutions for the resources" }
    }

While being easier to read and write Turtle has the drawback that it needs the interpreter in the application using the data. For this reason it is not typically used for application messaging. XML is the traditional format for RDF but can be difficult to read. The benefit of JSON-LD is that it can be formatted as easily readable and can be processed by most programming languages as it is based on JSON (Javascript Object Notation). JSON-LD can be directly used by javascript in web documents.

##Defining a new incident with required resources

Our new resource now can be linked with Incident data. We want to use a simple core ontology for the incidents for COncORDE that and enhance that with the vocabulary provided by EDXL. An incident description (here named as <Incident-2016-1000>) is a subclass of Incident class. Using RDF/Turtle language this can be expressed as: 

    <Incident-2016-1000> a con:Incident;
       rdfs:label "Incident-2016-1000";
       geo:location [ geo:lat 64.00000 ; geo:long 25.00000 ]
       time:hasBeginning [time:inXSDDateTime"2016-02-09T12:02:00Z"^^xsd:dateTime];
       edxl:category edxl:Extreme;
       rdfs:comment "An example incident showing how timing an location"@en.

Temporal and spatial information can be defined with [owl time](https://www.w3.org/TR/owl-time/) and geo ontologies.

We can now link the new required resource as participant of our incident (isParticipantOf is inverse relation of hasParticipant). The inverse relations are automatically added by reasoner into RDF database so now there is also property con:hasParticipant in the Incident data. 

    :NewActorName a con:Actor;
      edxl:category edxl:Required, edxl:Personnel;
      con:isParticipantOf <Incident-2016-1000>;
      edxl:specialInstructions “Describe the special instrcutions for the resources”.

Note tahat the COncORDE Incident model makes an distinction of Actors and non-human resources while EDXL standard treats both as resources.

##Reports
We have now in our COncORDE model the knowledge that we need some special resources. 

As part of producing a report about incident such as edxl:SitRep report we make a search of our data store about various types of resources needed and count them into ResponseResourcesTotal. EDXL vocabulary provides means to define various reports. Reports can provide counts of resources that are members of listed categories. 

    :Sitrep1 con:Report;
       edxl:category edxl:SitRep;
       edxl:hasCount [ a edxl:Count;
          edxl:category edxl:Required, edxl:Personnel;
          edxl:value 1
    ].

There are several types of report categories defined in EDXL vocabulary, for example edxl:HAVE that provide count of resources for individual hospital etc. Concorde ontology also defines a new report type con:WeatherForecast.

##Agents vs Roles

When we have a suitable person or resource (agent) that fulfils our need (role), we can provide the information in our data store and add information about the person that is assigned for that role.

    :NewActorName a con:Actor;
      edxl:category edxl:Required, edxl:Personnel;
      con:isParticipantOf <Incident-2016-1000>;
      edxl:specialInstructions “Describe here the special instrcutions for the resources”, 
      con:hasIdentity [a foaf:Person; foaf:name “Name of person”], 
      edxl:reportsTo <URIoforganizationX>.
