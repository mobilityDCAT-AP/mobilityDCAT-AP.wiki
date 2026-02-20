_Author_: Daham Mohammed Mustafa, Mario Scrocca

Validation of mobilityDCAT-AP metadata requires both syntax and schema validation of their RDF serialisation.

_Tip_: The mobilityDCAT-AP Generator Tool [[link]()https://mobilitydcat-ap.github.io/mobilitydcatap-ui/​] provides a web form to experiment with the minimum profile of mobilityDCAT-AP . By filling the form, you can view/download a validated RDF representation of the metadata inserted compliant with mobilityDCAT-AP. Different serialisations can be visualised.

## Syntax Validation 📄

**Question**: Am I generating a valid RDF output according to one of its syntaxes (Turtle, RDF/XML, JSON‑LD)?  

Each serialization has its own W3C specification document. The Terse RDF Triple Language ([Turtle](https://www.w3.org/TR/turtle/)) is usually the most human‑readable.

Most programming languages provide RDF parsing libraries:
- _Java_: RDF4J, Apache Jena  
- _Python_: RDFLib  
- _More languages_: https://github.com/semantalytics/awesome-semantic-web

Online tools are available for quick checks:
- [sketch.zazuko.com](https://sketch.zazuko.com/): Online or VS Code extension, supports multiple RDF syntaxes, visual graph view, highlights errors but with limited detail
- [RDFShape](https://rdfshape.weso.es/): Online RDF toolbox, converts between serializations, provides detailed error reporting, basic graph view

_Tip_: A valid XML document **is not** automatically a valid [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) export. Typical issues: missing or incorrect RDF namespaces/prefixes, incorrect use of `rdf:resource` with literals, wrong use of controlled vocabulary values, incorrect element nesting, `rdf:about` only for full URIs, `rdf:ID` for local IDs. More details and examples available [here](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Tips-1:-Common-Errors-in-RDF-XML-with-Fixes)

## Schema Validation ✔️

**Question**: Am I generating RDF metadata compliant with the mobilityDCAT‑AP specification? (e.g., classes, properties, cardinality, constraints, etc.)​

[SHACL](https://www.w3.org/TR/shacl/) Shapes Constraint Language is a W3C specification defining a language for validating RDF graphs against a set of conditions defined as _shapes_. mobilityDCAT-AP provides SHACL artefacts for validating metadata against the conditions defined within the specification. This ensures metadata conforms to the specification.

### The concept of validation via SHACL

First, one should differentiate between the following file types:
- **Data Graph**: refers to the file in which an RDF graph is represented; such graph contains information about a certain topic, in our case this is a real-life metadata description from a real-life mobility data portal, expressed in mobilityDCAT-AP, and serialised in RDF/XML, JSON-LD or TTL. 
- **Shapes Graphs**: refers to a SHACL shapes file in which constraints for a Data Graph are expressed as RDF. In our case, the [mobilityDCAT-AP SHACL shape file](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/validationFiles)

**Data Graph** + **Shapes Graph** → **Validation Report**

The objective of the validation is to check the Data Graph against the Shape Graph. SHACL relies on the [Closed World Assumption (CWA)](https://www.sciencedirect.com/topics/computer-science/closed-world-assumption) allowing to ensure RDF data (Data Graph) completeness and adherence to a specific structure (Shape Graph). Validation tools return warning or error messages, depending on the severity of the validation of the constraints (e.g., minimum and/or maximum cardinality, expected datatype, etc.).

### mobilityDCAT-AP SHACL Shapes

[mobilityDCAT-AP SHACL Shapes](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/validationFiles) are available in the repository. mobilityDCAT-AP uses **two complementary files** relying on the same approach used by DCAT-AP ([link](https://semiceu.github.io/DCAT-AP/releases/3.0.0/#validation-of-dcat-ap)):

#### Main File: `mobilitydcat-ap-shacl.ttl`
Structural validation:
- Cardinality (minCount, maxCount)
- Data types (xsd:string, xsd:date)
- URI patterns (controlled vocabularies)
- Language tags (sh:languageIn, sh:uniqueLang, sh:minLength)

#### Ranges File: `mobilitydcat-ap-shacl-ranges.ttl`
Semantic validation:
- Class membership (sh:class)
- Type checking (dcat:Dataset, foaf:Agent, skos:Concept)

Since mobilityDCAT-AP is a DCAT-AP extension, mobilityDCAT-AP metadata should be compatible with DCAT-AP specification. For this reason, mobilityDCAT-AP shapes are defined as additional constraint w.r.t. shapes defined for a corresponding DCAT-AP version. DCAT-AP shapes are imported via `owl:imports`, so it is important to make sure that the SHACL validator used supports the automatic import of remote shapes.

**SECTION TO BE REVIEWED**: describe repository structure and if there are differences between version 3.0.0 and previous versions, add additional details from DCAT-AP explanation ([link](https://semiceu.github.io/DCAT-AP/releases/3.0.0/#validation-of-dcat-ap)), add table specifying which DCAT-AP version (and related shapes) is targeted by each mobilityDCAT-AP version, etc.

### mobilityDCAT-AP Validation Tools

For detailed instructions, automated validation scripts, and Docker setup:

** [mobilityDCAT-AP Validation Repository](https://github.com/mobilityDCAT-AP/validation)**

**SECTION TO BE REVIEWED**: add content when resources are available.

### Other tools

Dedicated libraries can be used for programmatic validation against SHACL Shapes​. Libraries commonly used are [`pySHACL`](https://github.com/RDFLib/pySHACL) (Python) or [`rdf4j-shacl`](https://rdf4j.org/documentation/programming/shacl/) / [`jena-shacl`](https://jena.apache.org/documentation/shacl/) (Java).

Online tools:
- **SHACL Validator by EU Interoperability Test Bed​** [[link](https://www.itb.ec.europa.eu/shacl/any/upload)] Available also via API or as Command Line tool ([documentation](https://www.itb.ec.europa.eu/docs/guides/latest/validatingRDF/))​
- **SHACL Playground​** [[link](https://shacl.org/playground/​)] Newer implementation by Zazuko [[link](https://shacl-playground.zazuko.com/)]​ also available as a library [accessible here](https://github.com/zazuko/rdf-validate-shacl?tab=readme-ov-file).
- **RDFShape** [[link](​https://rdfshape.weso.es/shaclInfo)]
- **SHACL-Play** [[link](https://shacl-play.sparna.fr/play/validate)]