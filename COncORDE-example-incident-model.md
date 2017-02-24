Below is represented an example COncORDE incident model that is built on top of the COncORDE incident ontology and the EDXL vocabulary. 

The example describes a structure fire incident that occurs in a rural area. The incident is categorized as severe and it can cause evacuations and mass notifications, for example. Moreover, the incident model identifies multiple patients and their triage categories, as well as, involved emergency response resources. Finally, the incident model contains references to external content that provide additional information about the incident (e.g. pictures from the incident scene, weather forecast). 

```
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> . #Resource data framework
@prefix owl: <http://www.w3.org/2002/07/owl#> .              #Owl ontology language
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .      #RDF schema 
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .           #XML standard datatypes
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>.   #RDF vocabulary of spatially-located things using WGS84 as reference datum
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .         #XML standard datatypes
@prefix time: <http://www.w3.org/2001/XMLSchema#> .     #XML standard datatypes
@prefix edxl: <http://www.example.com/EDXL#> .     #edxl namespace tbd
@prefix foaf: <http://xmlns.com/foaf/0.1/>.       #Friend of a friend ontology for persons etc...
@prefix con: <http://www.purl.org/Concorde#> .     #Concorde namespace tbd
#An example incident description
<Incident-2016-1000> a con:Incident;
  rdfs:label "Incident-2016-2012"; #Generated label from day & number as an example
  geo:location [ geo:lat 40.741895 ; geo:long -73.989308 ] ;#No need to define incident as a geo entity to use properties
  time:hasBeginning [time:inDateTime "2016-20-12T12:02:00Z"^^xsd:dateTime]; #incident is a owl-time temporal entity
  rdfs:comment "A structure fire in rural area. Multiple victims,some with burn injuries."@en;
  edxl:IncidentCategory edxl:Fire;
  edxl:IncidentCategory edxl:CBRNE;
  edxl:hasCategory edxl:Extreme;
  edxl:SeverityCategory edxl:Severe;
  edxl:SignificantEventCategory edxl:EvacautionEvent;
  edxl:SignificantEventCategory edxl:MassNotificationEvent; 
  edxl:SignificantEventCategory edxl:InjuryEvent; 
  edxl:InfrastructureAffectedCategory edxl:AffectsRoadsAndHighways;
  con:hasParticipant <Patient-1016-Elvira-Bolte>, <Patient-1017-Maxwell-Evers>, <Patient-1018-Evelia-Carmen>, <Patient-1019-Darron-Crandall>,<Patient-1020-Ethelyn-Vidales>, <Patient-1021-Jami-Cuevas>, <Patient-1022-Clarisa-Paras>,<Patient-1023-Pamella-Hagerty>,<Patient-1024-Bryan-Hiers>,<Patient-1025-David-Howlett>, <Vehicle-Ambulance-190890>, <Person-2010-Pok-Bray>, <Person-2011-Johnie-Stotler>, <Person-2012-Byron-Moring>, <Person-2013-Audrea-Brockwell>,<Person-2014-Cassi-Hering>, <Person-2015-Marinda-Harsh>, <Person-2016-Alden-Vogus>, <Person-2017-Ria-Covington>, <Person-2018-Obdulia-Heron>, <Person-2019-Alesha-Kimler>;

  con:hasReport <Image-1001>, <Image-1002>, <Aide-memoire-card-1003>, <WeatherReport-1004>.  
  
  <Image-1001> a con:Image;
  rdfs:label "http://meg.erve.vtt.fi/concorde/img/sitrep/fire.png".
  
  <Aide-memoire-card-1003> a con:AideMemoireCard;
  rdfs:label "http://meg.erve.vtt.fi/concorde/img/sitrep/memory_card.png".
  
  <WeatherReport-1004> a con:WeatherReport;
  rdfs:label "WeatherReport-1004".
  
  <Vehicle-Ambulance-190890> a edxl:Vehicle;
  edxl:hasCategory edxl:Ambulance.
  
  <Person-2010-Pok-Bray> a con:Person;
  rdfs:label "Person-2010-Pok-Bray"; 
  con:hasRole con:PSAP_Operator;
  con:hasIdentity [foaf:Name "Pok Bray"].
  
  <Person-2011-Johnie-Stotler> a con:Person;
  rdfs:label "Person-2011-Johnie-Stotler"; 
  con:hasRole con:PSAP_Operator;
  con:hasIdentity [foaf:Name "Johnie Stotler"].
  
  <Person-2012-Byron-Moring> a con:Person;
  rdfs:label "Person-2012-Byron-Moring"; 
  con:hasRole con:FieldCommander;
  con:hasIdentity [foaf:Name "Byron Moring"].
  
  <Person-2013-Audrea-Brockwell> a con:Person;
  rdfs:label "Person-2013-Audrea-Brockwell"; 
  con:hasRole con:TriageRunner;
  con:hasIdentity [foaf:Name "Audrea Brockwell"].
  
  <Person-2014-Cassi-Hering> a con:Person;
  rdfs:label "Person-2014-Cassi-Hering"; 
  con:hasRole con:FieldMedic;
  con:hasIdentity [foaf:Name "Cassi Hering"].
  
  <Person-2015-Marinda-Harsh> a con:Person;
  rdfs:label "Person-2015-Marinda-Harsh"; 
  con:hasRole con:FieldMedic;
  con:hasIdentity [foaf:Name "Marinda Harsh"].
  
  <Person-2016-Alden-Vogus> a con:Person;
  rdfs:label "Person-2016-Alden-Vogus"; 
  con:hasRole con:FieldMedic;
  con:hasIdentity [foaf:Name "Alden Vogus"].
  
  <Person-2017-Ria-Covington> a con:Person;
  rdfs:label "Person-2017-Ria-Covington"; 
  con:hasRole con:TransportStaff;
  con:hasIdentity [foaf:Name "Ria Covington"].
  
  <Person-2018-Obdulia-Heron> a con:Person;
  rdfs:label "Person-2018-Obdulia-Heron"; 
  con:hasRole con:TransportStaff;
  con:hasIdentity [foaf:Name "Obdulia Heron"].
  
  <Person-2019-Alesha-Kimler> a con:Person;
  rdfs:label "Person-2019-Alesha-Kimler"; 
  con:hasRole con:EMSEnRouteStaff;
  con:hasIdentity [foaf:Name "Alesha Kimler"].
  
  <Patient-1016-Elvira-Bolte> a con:Patient;
  rdfs:label "Patient-1016-Elvira-Bolte"; 
  edxl:hasCategory edxl:Red;
  con:hasIdentity [foaf:Name "Elvira Bolte"].
  
  <Patient-1017-Maxwell-Evers> a con:Patient;
  rdfs:label "Patient-1017-Maxwell-Evers"; 
  edxl:hasCategory edxl:Red;
  edxl:ContingencyMedicalSpecialtyCode edxl:Burn;
  edxl:CasualtyAndIllnessCategory edxl:Evacuated;
  con:hasIdentity [foaf:Name "Maxwell Evers"].
  
  <Patient-1018-Evelia-Carmen> a con:Patient;
  rdfs:label "Patient-1018-Evelia-Carmen"; 
  edxl:hasCategory edxl:Yellow;
  con:hasIdentity [foaf:Name "Evelia Carmen"].
  
  <Patient-1019-Darron-Crandall> a con:Patient;
  rdfs:label "Patient-1019-Darron-Crandall"; 
  edxl:hasCategory edxl:Yellow;
  edxl:ContingencyMedicalSpecialtyCode edxl:Burn;
  con:hasIdentity [foaf:Name "Darron Crandall"].
  
  <Patient-1020-Ethelyn-Vidales> a con:Patient;
  rdfs:label "Patient-1020-Ethelyn-Vidales"; 
  edxl:hasCategory edxl:Yellow;
  edxl:ContingencyMedicalSpecialtyCode edxl:Burn;
  con:hasIdentity [foaf:Name "Ethelyn Vidales"].

  <Patient-1021-Jami-Cuevas> a con:Patient;
  rdfs:label "Patient-1021-Jami-Cuevas"; 
  edxl:hasCategory edxl:Yellow;
  con:hasIdentity [foaf:Name "Jami Cuevas"].
  
  <Patient-1022-Clarisa-Paras> a con:Patient;
  rdfs:label "Patient-1022-Clarisa-Paras"; 
  edxl:hasCategory edxl:Yellow;
  con:hasIdentity [foaf:Name "Clarisa Paras"].
  
  <Patient-1023-Pamella-Hagerty> a con:Patient;
  rdfs:label "Patient-1023-Pamella-Hagerty"; 
  edxl:hasCategory edxl:Green;
  con:hasIdentity [foaf:Name "Pamella Hagerty"].
  
  <Patient-1024-Bryan-Hiers> a con:Patient;
  rdfs:label "Patient-1024-Bryan-Hiers"; 
  edxl:hasCategory edxl:Green;
  edxl:CasualtyAndIllnessCategory edxl:Evacuated;
  con:hasIdentity [foaf:Name "Bryan Hiers"].
  
  <Patient-1025-David-Howlett> a con:Patient;
  rdfs:label "Patient-1025-David-Howlett"; 
  edxl:hasCategory edxl:Green;
  con:hasIdentity [foaf:Name "David Howlett"].
```
