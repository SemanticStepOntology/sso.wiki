# Specific use of ISO15926

The foundation of SSO is provided by the ISO-19926 series of standards:

`ISO 15926 “Industrial automation systems and integration — Integration of life-cycle data for process plants including oil and gas production facilities”`

In general, ISO 15926 provides a much deeper foundation compared to the ISO 10303 series of standards with clean separation of concepts and clear semantic. Conceptual basis of SSO is the **data model** as defined in [ISO 15926-2:2003](https://www.iso.org/standard/29557.html). One part of this data model focuses on a 4D approach to describe **Individuals** in time and space. Another part of this data model focuses on higher level classes (2nd and 3rd degree) and relations between them. SSO takes full advantage of the 4D approach, but decided to skip most of the higher level classes and relations between them. Instead SSO uses primarily individuals that are member of simple classes. As a consequence of this, SSO requires intensive use of an additional **isDefinedBy** relationship that is not needed for the original ISO 15926 approach. 

Note: Many debates on data model are about what is the correct approach and what is wrong. These question are typically not much useful as long as the alternative data models are consistent in itself. The real good question is about which data model is more appropriate for a particular use case. For SSO we decided that we want to model and implement things like parts, designs and physical individuals is a single unified way. As an example take the design of a house. It should not make any difference for the design of a house on whether it is an individual design for a specific place, or if the design is intended to be used for many houses to build.

There are different ways on how the data model as defined in ISO 15926-2 can be implemented. For the implementation in OWL/RDF there are two major approached defined in the standard:

One of the approaches is defined by part 7 "Template methodology" and part 8 "Web Ontology Language (OWL) implementation". This approach is extensively documented on [15926.org](https://15926.org/home/). Characteristic of this approach is that most of the relationships (except of rdf:type and rdfs:subClassOf) are realized by the introduction of new objects (from the template) with two properties for the two referenced objects. A good example of this methodology is given [here](https://15926.org/topics/template-intro/index.htm).

The other approach is defined in part 12, ISO/TS 15926-12:2018 ”Life-cycle integration ontology represented in Web Ontology Language (OWL)”. In this approach all relationships are defined as properties (owl:DatatypeProperty or owl:ObjectProperty) and implemented by a single triple. To realize further attributes or links to the relationship itself, punning is used to define a sub-property of the main property (rdfs:subPropertyOf).


:2003. For generic OWL/RDF implementations the following implementations are defined:
