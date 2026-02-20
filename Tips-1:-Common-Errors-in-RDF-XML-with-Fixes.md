_Author_: Mario Scrocca

A valid XML file may not be a valid RDF/XML file. We provide examples of common errors found in mobilityDCAT-AP metadata using the RDF/XML serialization. You can check the complete specification here: https://www.w3.org/TR/rdf-syntax-grammar/.

## Missing or Incorrect RDF Namespace

### Error: RDF elements used without defining the RDF namespace ❌
```xml
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    <rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
        <rdf:type rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
        <dcterms:title>My Data Source</dcterms:title>
    </rdf:Description>
</rdf:RDF>
```
- **Problem:** The `dcterms` namespace is missing.

### Fix: Add the namespace ✅ 
```xml
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:dcterms="http://purl.org/dc/terms/">
    <rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
        <rdf:type rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
        <dcterms:title>My Data Source</dcterms:title>
    </rdf:Description>
</rdf:RDF>
```

## Incorrect Use of `rdf:resource` in Literals

### Error: Using `rdf:resource` for a literal ❌ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <dcterms:title rdf:resource="My Data Source"/>
</rdf:Description>
```
- **Problem:** `rdf:resource` is for **URIs**, but `dcterms:title` is a literal.

### Fix: Use a text value inside the tag ✅ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <dcterms:title>My Data Source</dcterms:title>
</rdf:Description>
```

## Incorrect referencing of Controlled Vocabularies

### Error: Not using `rdf:resource` to reference a value of a Controlled Vocabulary ❌ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
    <mobilitydcatap:mobilityTheme>https://w3id.org/mobilitydcat-ap/mobility-theme/other</mobilitydcatap:mobilityTheme>		
</rdf:Description>
```
- **Problem:** The referenced value is a **URI** and not a Literal. Therefore, `rdf:resource` should be used.

### Fix: Use `rdf:resource` ✅ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source">
   <mobilitydcatap:mobilityTheme rdf:resource="https://w3id.org/mobilitydcat-ap/mobility-theme/other"/>
</rdf:Description>
```

## Using `rdf:about` and `rdf:ID` Incorrectly

### Error: Mixing `rdf:about` (full URIs, de-referenceable) and `rdf:ID` ❌ 

Local ID for blank nodes, can be used to reference a Node without assigning to it a full IRI.

```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source" rdf:ID="my-data-source"/>
```
- **Problem:** You cannot use both `rdf:about` and `rdf:ID` in the same element.

### Fix: Use only one ✅ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/MobilityDataset#my-data-source"/>
```
OR  
```xml
<rdf:Description rdf:ID="my-data-source"/>
```

## Incorrect Datatype Handling

### Error: Using an incorrect datatype format ❌ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/DataCatalogueRecord/MobilityDataset#my-data-source">
    <dcterms:modified rdf:datatype="dateTime">2025-03-07T08:33:25.005Z</dcterms:modified>
</rdf:Description>
```
- **Problem:** Datatypes must be **fully qualified URIs**.

### Fix: Use the correct datatype URI ✅ 
```xml
<rdf:Description rdf:about="https://my-nap.com/data/DataCatalogueRecord/MobilityDataset#my-data-source">
    <dcterms:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2025-03-07T08:33:25.005Z</dcterms:modified>
</rdf:Description>
```

