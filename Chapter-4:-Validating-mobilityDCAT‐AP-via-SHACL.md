**Authors**: Daham Mohammed Mustafa, Mario Scrocca

Validation of mobilityDCAT-AP metadata requires both **syntax validation** (ensuring valid RDF) and **schema validation** (ensuring compliance with the mobilityDCAT-AP specification).

## 1. Syntax Validation 📄

**Question:** *Am I generating a valid RDF output according to one of its syntaxes (Turtle, RDF/XML, JSON-LD)?*

Each RDF serialization has its own W3C specification. The **Terse RDF Triple Language (Turtle)** is generally considered the most human-readable syntax.

Most programming languages provide RDF parsing libraries:

- **Java:** RDF4J, Apache Jena
- **Python:** RDFLib
- **More languages:** https://github.com/semantalytics/awesome-semantic-web

### Online syntax validation tools

- **[sketch.zazuko.com](https://sketch.zazuko.com/)**  
  Supports multiple RDF syntaxes, provides a visual graph view, and highlights syntax errors.

- **[RDFShape](https://rdfshape.weso.es/)**  
  RDF toolbox that supports format conversion, detailed error reporting, and graph visualization.

### Common RDF/XML Pitfalls

> ⚠️ A valid XML document is not automatically a valid RDF/XML document.

Typical issues include:

- Missing or incorrect RDF namespaces/prefixes
- Incorrect use of `rdf:resource` with literal values
- Wrong use of controlled vocabulary values
- Incorrect element nesting
- Using `rdf:about` for non-URI identifiers
- Misuse of `rdf:ID` and `rdf:about`

For detailed explanations and examples, see the [Appendix A](#Appendix%20A) at the bottom of this page.

---

## 2. Schema Validation ✔️

**Question:** *Am I generating RDF metadata compliant with the mobilityDCAT-AP specification (classes, properties, cardinality, constraints, etc.)?*

### SHACL Shapes Constraint Language

**SHACL (Shapes Constraint Language)** is a W3C recommendation that defines a language for validating RDF graphs against a set of conditions expressed as RDF shapes.

mobilityDCAT-AP provides SHACL artefacts for validating metadata against the constraints defined by the specification. This allows metadata publishers to verify that their metadata conforms to mobilityDCAT-AP.

### Validation Concept

```
Data Graph + Shapes Graph → Validation Report
```

Where:

- **Data Graph**: an RDF graph containing metadata records expressed using mobilityDCAT-AP and serialized in RDF/XML, JSON-LD, Turtle, etc.
- **Shapes Graph**: a SHACL file expressing validation constraints, such as cardinality rules, datatypes, and class requirements.

The objective of validation is to check the **Data Graph** against the **Shapes Graph**.

SHACL validation relies on the **Closed World Assumption (CWA)**, allowing completeness and structural conformance checks that are not possible under the standard RDF Open World Assumption.

Validation tools return warnings or errors depending on the severity of violated constraints, such as:

- Missing mandatory properties
- Incorrect cardinality
- Invalid datatypes
- Invalid class assignments
- Invalid controlled vocabulary usage

---

## 3. mobilityDCAT-AP SHACL Shapes

mobilityDCAT-AP provides two complementary SHACL files:

| File | Purpose |
|--------|---------|
| [`mobilitydcat-ap-shacl.ttl`](https://github.com/mobilityDCAT-AP/validation/blob/main/shacl/mobilitydcat-ap-shacl.ttl) | Core constraints |
| [`mobilitydcat-ap-shacl-ranges.ttl`](https://github.com/mobilityDCAT-AP/validation/blob/main/shacl/mobilitydcat-ap-shacl-ranges.ttl) | Constraints on ranges of properties |

### Relationship with DCAT-AP

Since mobilityDCAT-AP is an extension of DCAT-AP, mobilityDCAT-AP metadata is expected to remain compatible with the corresponding DCAT-AP specification.
For this reason, mobilityDCAT-AP SHACL shapes are defined as additional constraints on top of the SHACL shapes provided by DCAT-AP.
DCAT-AP shapes are imported through `owl:imports`.

> **Important:** Ensure that the SHACL validator used supports automatic loading of imported SHACL files via `owl:imports`.

### To Be Reviewed

The following section should be expanded in future versions:

- Description of the SHACL repository structure
- Differences between SHACL artefacts in version 3.0.0 and previous releases
- Additional explanations derived from the DCAT-AP validation documentation
- A compatibility table mapping:
  - mobilityDCAT-AP version
  - corresponding DCAT-AP version
  - associated SHACL artefacts

---

## 4. Automated Validation

### Recommended: mobilityDCAT-AP Validation Repository

**Repository:**  
https://github.com/mobilityDCAT-AP/validation

The repository provides:

- Python validation scripts
- Docker support
- Multi-format RDF validation
- Detailed violation reports
- Batch validation capabilities
- Comprehensive test suites

---

## 5. Other SHACL Validation Tools

### Programmatic Validation Libraries

#### Python

- [pySHACL](https://github.com/RDFLib/pySHACL)

#### Java

- [rdf4j-shacl](https://rdf4j.org/documentation/programming/shacl/)
- [jena-shacl](https://jena.apache.org/documentation/shacl/)

### Online Validation Tools

- **EU Interoperability Test Bed SHACL Validator**  
  https://www.itb.ec.europa.eu/shacl/any/upload

  Also available through:
  - REST APIs
  - Command-line interfaces

- **SHACL Playground**  
  https://shacl-playground.zazuko.com/

- **RDFShape**  
  https://rdfshape.weso.es/shaclInfo

- **SHACL-Play**  
  https://shacl-play.sparna.fr/play/validate

---

## 6. Experiment and Learn

The **mobilityDCAT-AP Generator Tool** provides an easy way to explore the specification and generate valid metadata.

https://mobilitydcat-ap.github.io/mobilitydcatap-ui/

---

## References

- SHACL W3C Recommendation  
  https://www.w3.org/TR/shacl/

- mobilityDCAT-AP Specification  
  https://w3id.org/mobilitydcat-ap/releases/1.1.0/

- DCAT-AP Validation Approach  
  https://semiceu.github.io/DCAT-AP/releases/3.0.0/#validation-of-dcat-ap

---

## Appendix A

A valid XML file may not be a valid RDF/XML file. We provide examples of five common errors found in mobilityDCAT-AP metadata using the RDF/XML serialization. You can check the complete specification here: https://www.w3.org/TR/rdf-syntax-grammar/.

1. **Missing or Incorrect RDF Namespace Error**: RDF elements used without defining the RDF namespace

```xml
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    <rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
        <rdf:type rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
        <dcterms:title>My Data Source</dcterms:title>
    </rdf:Description>
</rdf:RDF>
```
 ✅ The problem is that the `dcterms` namespace is missing. Correct snippet:

```xml
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:dcterms="http://purl.org/dc/terms/">
    <rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
        <rdf:type rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
        <dcterms:title>My Data Source</dcterms:title>
    </rdf:Description>
</rdf:RDF>
```

2. **Incorrect Use of `rdf:resource` in Literals**: using `rdf:resource` for a literal

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <dcterms:title rdf:resource="My Data Source"/>
</rdf:Description>
```
 ✅ `rdf:resource` is for **URIs**, but `dcterms:title` is a literal. The text value should be inside the tag. Correct snippet:

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <dcterms:title>My Data Source</dcterms:title>
</rdf:Description>
```

3. **Incorrect referencing of Controlled Vocabularies**: Not using `rdf:resource` to reference a value of a Controlled Vocabulary

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <mobilitydcatap:mobilityTheme>https://w3id.org/mobilitydcat-ap/mobility-theme/other</mobilitydcatap:mobilityTheme>		
</rdf:Description>
```
✅ The referenced value is a **URI** and not a Literal. Therefore, `rdf:resource` should be used.

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
   <mobilitydcatap:mobilityTheme rdf:resource="https://w3id.org/mobilitydcat-ap/mobility-theme/other"/>
</rdf:Description>
```

4. **Using `rdf:about` and `rdf:ID` incorrectly**: Mixing `rdf:about` (full URIs, de-referenceable) and `rdf:ID` (Local ID for blank nodes, can be used to reference a Node without assigning to it a full IRI)

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source" rdf:ID="my-data-source"/>
```

✅ You cannot use both `rdf:about` and `rdf:ID` in the same element. Use only one.

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source"/>
```
OR  
```xml
<rdf:Description rdf:ID="my-data-source"/>
```

5. **Incorrect Datatype Handling**: Using an incorrect datatype format

```xml
<rdf:Description rdf:about="https://my-nap.com/data/DataCatalogueRecord/MobilityDataset#my-data-source">
    <dcterms:modified rdf:datatype="dateTime">2025-03-07T08:33:25.005Z</dcterms:modified>
</rdf:Description>
```
 ✅ Datatypes must be **fully qualified URIs**.

```xml
<rdf:Description rdf:about="https://my-nap.com/data/DataCatalogueRecord/MobilityDataset#my-data-source">
    <dcterms:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2025-03-07T08:33:25.005Z</dcterms:modified>
</rdf:Description>
```

