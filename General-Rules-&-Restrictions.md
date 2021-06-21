# General Definitions, Rules & Restrictions

## Closed World and NamedGraph

OWL is defined with an [Open-world assumption](https://en.wikipedia.org/wiki/Open-world_assumption). 
This is not the case for SSO where all data must follow the [Closed-world assumption](https://en.wikipedia.org/wiki/Closed-world_assumption). 

The closed world is defined by the [NamedGraph](https://en.wikipedia.org/wiki/Named_graph) in which a set of statements are made in addition to the statements in other NamedGraphs that are either directly or indirectly imported by `owl:imports`. The collection of a single NamedGraph (the default one) and all the other directly or indirectly imported NamedGraphs are called a [(GIT) Namespace](https://git-scm.com/docs/gitnamespaces). Statements that are not made within a Namespace are not TRUE for this Namespace.

As a consequence of the above, all statements in SSO must be defined within a NamedGraph. Each NamedGraph is identified by an [IRI](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier) that must be an [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) and that is not allow to contain any fragment identifier. A Namespace is identified by the same IRI as its default NamedGraph. In RDF this is also known as the **Namespace IRI**. For SSO the use of random UUID-URNs for application data is preferred; example:

    `urn:uuid:d095c4ef-4bb9-4fbb-8f07-c11bd9ad854f`

According to RDF a statement is defined by a [Triple](https://www.w3.org/TR/rdf11-primer/#section-triple) consisting of three [Resources](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#dfn-resource) called:

`<subject> <predicate> <object>`

In the case that the subject is a URI (so it is not a blank node or a collection), then the base string must be the same as the Namespace IRI followed by a fragment identifier, and therefore separated by a "#". By this every statement is owned by exactly one NamedGraph. For application data the use of a random UUID as fragment is preferred; example of a resource URI with two UUIDs, one for the base URN and one for the fragment:

    `urn:uuid:d095c4ef-4bb9-4fbb-8f07-c11bd9ad854f#1228fe81-6597-4b38-9347-dcacbfe56eb1`

Blank nodes and collections are owned by the NamedGraph in which they are defined.

## OWL2, but no Reasoning

SSO is based on the [OWL 2 Web Ontology Language](https://www.w3.org/TR/owl2-overview/). This is indicated by the fact that every NamedGraph has to contain an owl:Ontology statement. Example:

`<urn:uuid:d095c4ef-4bb9-4fbb-8f07-c11bd9ad854f>	a	owl:Ontology .`

SSO does not rely on general purpose inferencing/reasoning.
Instead all ontologies (higher level ones on schema level, and lower level ones for application data)
have to provide the minimal needed amount of information explicitly. This minimal amount is defined by the following rules:

Rules:
* Rules on properties:
  * If an object o1 is a property this must be stated explicitly by either one of the following statements:

	`:o1 rdf:type rdf:Property .`  
	`:o1 rdf:type owl:ObjectProperty .`  
	`:o1 rdf:type owl:DatatypeProperty .`  
  * if a property :o1 is a direct specialization of another property :o2 this must be stated explicitly by:

	`:o1 rdfs:subPropertyOf :o2 .`  
	Note: sub-specialzation must not be stated this way.

* Rules on classes:
  * If an object o1 is a class this must be stated explicitly by:

	`:o1 rdf:type owl:Class .`  
  * If a class o1 is a direct specialization of another one :o2 this must be stated explicitly by:

	`:o1 rdfs:subClassOf :o2 .`  
	Note: sub-specialzation must not be stated this way.

* Rules on individuals:
  * If an object o1 is a member of a class o2 this must be stated explicitly by:

	`:o1 rdf:type :o2 .`  
	Note: Only the most specific sub-classes are indicated this way.
