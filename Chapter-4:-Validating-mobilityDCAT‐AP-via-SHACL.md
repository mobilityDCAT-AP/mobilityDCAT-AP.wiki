# Chapter 4: Validating mobilityDCAT‐AP via SHACL

## What is SHACL Validation?

SHACL (Shapes Constraint Language) validates RDF data against shape definitions. For mobilityDCAT-AP, this ensures metadata conforms to the specification.

**Data Graph** + **Shapes Graph** → **Validation Report**

---

## SHACL Files Structure

mobilityDCAT-AP uses **two complementary files**:

### Main File: `mobilitydcat-ap-shacl.ttl`
Structural validation:
- Cardinality (minCount, maxCount)
- Data types (xsd:string, xsd:date)
- URI patterns (controlled vocabularies)
- Language tags (sh:languageIn, sh:uniqueLang, sh:minLength)

### Ranges File: `mobilitydcat-ap-shacl-ranges.ttl`
Semantic validation:
- Class membership (sh:class)
- Type checking (dcat:Dataset, foaf:Agent, skos:Concept)

**Use both together** for complete validation. Main file works standalone for quick structural checks.

---

## Quick Start

**Files:**
- Shapes: [releases/1.1.0/shacl/](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/tree/main/releases/1.1.0/shacl)
- Examples: [mobilityDCAT-AP Examples](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#examples)
- Specification: [mobilityDCAT-AP 1.1.0](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html)

**Online Validator:**
- [SHACL Playground](https://shacl.org/playground/)

---

## Validation Scripts & Docker

For detailed instructions, automated validation scripts, and Docker setup:

**→ [mobilityDCAT-AP Validation Repository](https://github.com/mobilityDCAT-AP/validation)**

---

## What Gets Validated

The shapes check:
- Required properties exist
- Correct data types
- Valid URIs from controlled vocabularies
- Language tags on text (§8)
- No empty strings
- Cardinality constraints

---

## Notes

- mobilityDCAT-AP shapes define **additions** to DCAT-AP 3.0.1
- DCAT-AP 3.0.1 shapes imported automatically via `owl:imports`
- Both files needed for complete validation