# Chapter 4: Validating mobilityDCAT-AP via SHACL

_Authors_: Daham Mohammed Mustafa, Mario Scrocca

Validation of mobilityDCAT-AP metadata requires both **syntax validation** (valid RDF) and **schema validation** (compliant with mobilityDCAT-AP specification).

---

## Quick Start

**For automated validation with detailed test suites:**  
→ **[mobilityDCAT-AP Validation Repository](https://github.com/mobilityDCAT-AP/validation)**

Includes:
- Python validation scripts
- Docker support
- Comprehensive test cases
- Full documentation

---

## 1. Syntax Validation

**Question**: _Is my output valid RDF according to its syntax (Turtle, RDF/XML, JSON-LD)?_

**Quick validation tools:**
- [sketch.zazuko.com](https://sketch.zazuko.com/) - Visual graph view, syntax highlighting
- [RDFShape](https://rdfshape.weso.es/) - Format conversion, detailed error reporting

**Common pitfall:**  
⚠️ Valid XML ≠ Valid RDF/XML. See [Common RDF/XML Errors](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Tips-1:-Common-Errors-in-RDF-XML-with-Fixes).

---

## 2. Schema Validation 

**Question**: _Does my metadata comply with mobilityDCAT-AP specification?_

### SHACL Validation Concept
```
Data Graph (your metadata) + Shapes Graph (SHACL rules) → Validation Report
```

mobilityDCAT-AP provides **two complementary SHACL files**:

| File | Purpose |
|------|---------|
| [mobilitydcat-ap-shacl.ttl](https://github.com/mobilityDCAT-AP/validation/blob/main/shacl/mobilitydcat-ap-shacl.ttl) | **Structural validation**: cardinality, datatypes, URI patterns, language tags |
| [mobilitydcat-ap-shacl-ranges.ttl](https://github.com/mobilityDCAT-AP/validation/blob/main/shacl/mobilitydcat-ap-shacl-ranges.ttl) | **Semantic validation**: class membership, type checking |

**Download shapes:**  
→ [mobilityDCAT-AP SHACL Shapes](https://github.com/mobilityDCAT-AP/validation/tree/main/shacl)

---

## 3. Automated Validation 🛠️

### Recommended: Use Validation Repository

→ **[github.com/mobilityDCAT-AP/validation](https://github.com/mobilityDCAT-AP/validation)**

**Features:**
- ✓ Python scripts with multi-format RDF support
- ✓ Docker containerization
- ✓ Comprehensive test suites
- ✓ Detailed violation reports
- ✓ Batch validation

**Quick example:**
```bash
docker run -v $(pwd)/data:/data mobilitydcat-validator --data /data/my-metadata.ttl --shacl /validation/shacl/
```

Full guide: [docs/README.md](https://github.com/mobilityDCAT-AP/validation/blob/main/docs/README.md)

---

## 4. Other Validation Tools

### Programming Libraries
- Python: [pySHACL](https://github.com/RDFLib/pySHACL)
- Java: [rdf4j-shacl](https://rdf4j.org/documentation/programming/shacl/), [jena-shacl](https://jena.apache.org/documentation/shacl/)

### Online Tools
- [EU Interoperability Test Bed](https://www.itb.ec.europa.eu/shacl/any/upload) - API & CLI available
- [SHACL Playground](https://shacl-playground.zazuko.com/)
- [RDFShape](https://rdfshape.weso.es/shaclInfo)
- [SHACL-Play](https://shacl-play.sparna.fr/play/validate)

---

## 5. Experiment & Learn

Try the [mobilityDCAT-AP Generator](https://mobilitydcat-ap.github.io/mobilitydcatap-ui/) - web form to create validated metadata and explore different RDF serializations.

---

## Resources

- [SHACL W3C Specification](https://www.w3.org/TR/shacl/)
- [mobilityDCAT-AP Specification](https://w3id.org/mobilitydcat-ap/releases/1.1.0/)
- [DCAT-AP Validation Approach](https://semiceu.github.io/DCAT-AP/releases/3.0.0/#validation-of-dcat-ap)