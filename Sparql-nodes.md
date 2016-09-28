### Projects and Nodes over the Semantic Web
A semantic web project is a project, made of node schema, that gets its data from a semantic web endpoint instead of a relational database server. Since SW endpoints use a graph data model (RDF) instead of the relational model, the selection part of the SW nodes must express a graph pattern query instead of a relational query. Therefore SW nodes have a specific syntax for the selection part.

#### Declaring a Semantic Web Project
Currently the name of a SPARQL project must start with the **SPARQL_** prefix. In addition, the project **must have** a String named “prefix:” (note the colon) that contains the prefixes to be used for all the project queries. A typical value for this string would be:

    PREFIX owl: <http://www.w3.org/2002/07/owl#> 
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#> 
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
    PREFIX foaf: <http://xmlns.com/foaf/0.1/> 
    PREFIX dc: <http://purl.org/dc/elements/1.1/> 
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#> 
    PREFIX dbo: <http://dbpedia.org/ontology/>

The database connection of the project must contain the IRI of the sparql enpoint to query, e.g. http://dbpedia.org/sparql .

#### Declaring SPARQL nodes
The general structure of a node is similar to the structure of a relational node. The syntax is

    'node' NodeName '[' ParameterList ']'
    Content
    'from' [ ['named'] iri]
    ['select'] ['distinct'] '{' GroupGraphPattern '}'
    ['group by' GroupCondition+ ['having' HavingCondition+] ]
    ['order by' OrderCondition+ ]
    ['limit' NumberOrParameter 'offset' NumberOrParameter]

The following node displays 20 luxury cars from dbpedia

    node luxury_cars 
    <h2>("This node represents all luxury cars"),
    <ul>({ <li>( ?name," is manufactured by - ",?manufacturer) }) 
    from {
      ?car <http://purl.org/dc/terms/subject>
      <http://dbpedia.org/resource/Category:Luxury_vehicles> .
      ?car foaf:name ?name .
      ?car dbo:manufacturer ?man .
      ?man foaf:name ?manufacturer 
    }
    limit 20

The non-terminals GroupGraphPattern, GroupCondition, etc. are defined as in the SPARQL 1.1 definition (http://www.w3.org/TR/sparql11-query/) with a little extension allowing variables to be 
* usual SPARQL variables: ?_identifier_
* node parameters: _identifier_
* lazy system variables [_identifier_], e.g. [USER]
* lazy project internationalized strings [?_identifier_] 

Parameters may appear anywhere in a node declaration. Their actual value is either a literal (“xyz”^^type) or a URI (<xyz>). This differs from the relational implementation in which parameters are always considered as strings. 

Example: display n classes that have a name in Spanish, together with 3 instances of each class.

    node OWLClasses[n] 
    <h2>(n, " classes with a name in Spanish"), 
    <ul>(
     {
       <li>(str(?cname), concat(" IRI: ", ?c),
            " ", include SomeInstancesOf[?c]
           )
     })
    from distinct {
      ?c a owl:Class . ?c rdfs:label ?cname .
      FILTER ( lang(?cname) = "es" )
    } limit n

    node SomeInstancesOf[cls]
      <ul>(
       {
        <li>(?x)
       })
    from { ?x a cls } 
    limit 3


#### LIMIT” and “OFFSET”
In the official SPARQL syntax, the limit and offset values must be integer constants ([0-9]+). No function application is allowed. To circumvent this problem, the limit or offset value can be computed as an expressions in a link parameter, as in the following example. 

    node ConceptsSlice[f,lim] 
    <h2>("All Concepts"), 
    <ul>(
      { <li>(?k, " ") }
    ), 
    <p>(href ConceptsSlice[f+lim,lim]("next"))
    from distinct {?s a ?k } 
    order by ?k 
    limit lim offset f

#### Semantics
A node definition node n[P] contentPart fromPart is translated to
* an output template string Out
* a query template string Query

Instantiation of a node with parameter values v1 , ... , vk . The parameter values are character sequences that represent RDF nodes according to the RDF/SPARQL syntax, either literal (number or “string” or “lexical-form”^^type or NIL or true/false) or resources (<iri> or prefix:suffix). The node content is obtained as follows

1. the parameter placeholders in the query template are replaced by the parameter values.
2. the query is executed
3. for each query answer (variable assignment) the output template is instantiated by replacing the SPARQL variable placeholders by their value in the answer and each parameter or Lazy variable by its value

