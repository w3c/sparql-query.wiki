This is what I generated for Virtuoso.  Along with (minimal) EARL information there is results for each query that produced results.

The format of the results is an RDF list of binding sets.  A binding set is an RDF list of bindings.  A binding is an RDF node with an earlr:variable and an earlr:value value.  The result might need a bit of work to be Turtle as some engines don't return identifiers for blank nodes, leading to illegal blank node syntax.

```
@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-empty-bgp-01> ;
   dct:title "EXISTS - empty BGP - subSELECT" ;
   earlr:answer (  (  [ earlr:variable "_star_fake" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-empty-bgp-02> ;
   dct:title "EXISTS - empty BGP - VALUES" ;
   earlr:answer (  (  [ earlr:variable "_star_fake" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bad-syntax-01> ;
   dct:title "EXISTS - BIND undefined" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10002 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10009 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10014 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bad-syntax-02> ;
   dct:title "EXISTS - VALUES undefined" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bad-syntax-03> ;
   dct:title "EXISTS - BOUND undefined" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10002 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10009 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10014 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bad-syntax-04> ;
   dct:title "EXISTS - sub-SELECT undefined - 1" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bad-syntax-05> ;
   dct:title "EXISTS - sub-SELECT undefined - 2" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-good-syntax-01> ;
   dct:title "EXISTS - BIND" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10002 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10009 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10014 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bgp-1> ;
   dct:title "EXISTS - BGP-1" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value _:nodeID://b10001 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10006 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10008 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10013 ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bgp-2> ;
   dct:title "EXISTS - BGP-2" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value _:nodeID://b10001 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10006 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10008 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10013 ] ) (  [ earlr:variable "x" ; earlr:value _:nodeID://b10018 ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-minus-1> ;
   dct:title "EXISTS - MINUS-1" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exist-subselect-hidden> ;
   dct:title "EXISTS - Substitute a subselect hidden variable" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10002 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10009 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10014 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exist-subselect-no-projection> ;
   dct:title "EXISTS - Substitute a subselect variable without projection" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10002 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10009 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10014 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) (  [ earlr:variable "o" ; earlr:value "val" ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-bind-01> ;
   dct:title "EXISTS - BIND expression" ;
   earlr:answer (  (  [ earlr:variable "X" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-bind-02> ;
   dct:title "EXISTS - BIND expression - empty data" ;
   earlr:answer (  (  [ earlr:variable "X" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-group-by-01> ;
   dct:title "EXISTS - GROUP BY expression" ;
   earlr:answer (  (  [ earlr:variable "C" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-group-by-02> ;
   dct:title "EXISTS - GROUP BY expression - empty data" ;
   earlr:answer (  (  [ earlr:variable "C" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-order-by-01> ;
   dct:title "EXISTS - ORDER BY expression" ;
   earlr:answer (  (  [ earlr:variable "_star_fake" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-order-by-02> ;
   dct:title "EXISTS - ORDER BY expression - empty data" ;
   earlr:answer (  (  [ earlr:variable "_star_fake" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-select-01> ;
   dct:title "EXISTS - SELECT expression" ;
   earlr:answer (  (  [ earlr:variable "X" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-expr-select-02> ;
   dct:title "EXISTS - SELECT expression - empty data" ;
   earlr:answer (  (  [ earlr:variable "X" ; earlr:value "val"^^<http://www.w3.org/2001/XMLSchema#integer ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bnode-01> ;
   dct:title "EXISTS - Data blank node, no BGP match" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-bnode-02> ;
   dct:title "EXISTS - Data blank node, same blank node BGP match" ;
   earlr:answer (  (  [ earlr:variable "o" ; earlr:value _:nodeID://b10003 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10010 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10015 ] ) (  [ earlr:variable "o" ; earlr:value _:nodeID://b10020 ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-filter-01> ;
   dct:title "EXISTS - FILTER" ;
   earlr:answer (  (  [ earlr:variable "v" ; earlr:value <ex:a> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-filter-02> ;
   dct:title "EXISTS - SELECT * - FILTER" ;
   earlr:answer (  (  [ earlr:variable "v" ; earlr:value <ex:a> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#exists-filter-03> ;
   dct:title "EXISTS - SELECT ?v - FILTER" ;
   earlr:answer (  (  [ earlr:variable "v" ; earlr:value <ex:a> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#minus-filter-01> ;
   dct:title "MINUS - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#minus-filter-02> ;
   dct:title "MINUS - SELECT * - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#minus-filter-03> ;
   dct:title "MINUS - SELECT ?v - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#not-exists-filter-01> ;
   dct:title "NOT EXISTS - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#not-exists-filter-02> ;
   dct:title "NOT EXISTS - SELECT * - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#not-exists-filter-03> ;
   dct:title "NOT EXISTS - SELECT ?v - FILTER" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <#scope-filter-01> ;
   dct:title "Scope: SELECT ?w - FILTER ?v" ;
   earlr:answer (  (  [ earlr:variable "v" ; earlr:value <ex:a> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsBlank01> ;
   dct:title "EXISTS substitution to blank node" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsBound01> ;
   dct:title "EXISTS substitution to variable in BOUND" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/c> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsHernandez01> ;
   dct:title "EXISTS substitution into disconnected variable" ;
   earlr:answer (  (  [ earlr:variable "parent" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsHernandez02> ;
   dct:title "EXISTS substitution into disconnected variable" ;
   earlr:answer (  (  [ earlr:variable "parent" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsMinus01> ;
   dct:title "EXISTS substitution that removes shared variable in MINUS" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsScope01> ;
   dct:title "BIND in EXISTS to FILTER variable" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsScope02> ;
   dct:title "Twin BIND in EXISTS to FILTER variables with same value" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/t> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/t> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) (  [ earlr:variable "x" ; earlr:value <http://www.example.org/s> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery01> ;
   dct:title "SELECT in EXISTS with projection to FILTER variable" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery02> ;
   dct:title "SELECT inside group in EXISTS with projection to FILTER variable" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery03> ;
   dct:title "Twin SELECT in EXISTS for FILTER variables with same value" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery04> ;
   dct:title "SELECT in EXISTS with disconnected FILTER variable" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery05> ;
   dct:title "SELECT in EXISTS with disconnected FILTER variable" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery06> ;
   dct:title "SELECT in EXISTS with connected FILTER variable with AS" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery07> ;
   dct:title "SELECT in EXISTS with connected FILTER variable with AS" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery08> ;
   dct:title "SELECT in EXISTS with connected FILTER variable checking BOUND" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery09> ;
   dct:title "SELECT in EXISTS with disconnected FILTER variable and grouping" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery10> ;
   dct:title "SELECT in EXISTS with connected FILTER variable with different value" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsSubquery11> ;
   dct:title "SELECT in EXISTS with twin connected FILTER variables with different values" ;
   earlr:answer (  (  [ earlr:variable "x" ; earlr:value <http://www.example.org/b> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsValues01> ;
   dct:title "VALUES in EXISTS for FILTER variable" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#existsValues02> ;
   dct:title "Twin VALUES in EXISTS for FILTER variables with same value" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .



@prefix earl: <http://www.w3.org/ns/earl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix doap: <http://usefulinc.com/ns/doap#> .
@prefix foaf: <http://xmlns.com/foaf/1.0/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix earlr: <http://example.org/result/> .

_:pfps rdf:type foaf:Person ;
       foaf:name "Peter F. Patel-Schneider" .

_:Virtuoso doap:name "Virtuoso" ; rdf:type doap:Project .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#exists01> ;
   dct:title "Exists with one constant" ;
   earlr:answer (  (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value <http://www.example.org/o> ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value <http://www.example.org/o1> ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value <http://www.example.org/o2> ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value _:nodeID://b10004 ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value _:nodeID://b10011 ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value _:nodeID://b10016 ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] [ earlr:variable "o" ; earlr:value _:nodeID://b10021 ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#exists02> ;
   dct:title "Exists with ground triple" ;
   earlr:answer (  (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] ) (  [ earlr:variable "s" ; earlr:value <http://www.example.org/t> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#exists03> ;
   dct:title "Exists within graph pattern" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:failed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#exists04> ;
   dct:title "Nested positive exists" ;
   earlr:answer (  (  [ earlr:variable "s" ; earlr:value <http://www.example.org/s> ] [ earlr:variable "p" ; earlr:value <http://www.example.org/p> ] ) ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .

[] rdf:type earl:Assertion ;
   earl:assertedBy _:pfps ;
   earl:subject _:Virtuoso ;
   earl:test <http://www.w3.org/2009/sparql/docs/tests/data-sparql11/exists/manifest#exists05> ;
   dct:title "Nested negative exists in positive exists" ;
   earlr:answer (  ) ;
   earl:result [ rdf:type earl:TestResult ; earl:outcome earl:passed ] .
```


