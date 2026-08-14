Authors: Peter Lubrich, Ben Witsch, Jasper Beernaerts, Sara de Oliveira, Mario Scrocca, Lina Molinas Comet
  
This chapter serves as an operational manual to guide NAP operators in the implementation phase of mobilityDCAT-AP.

## 1. How should I implement mobilityDCAT-AP?  
  
As a part of the information model for the metadata registry of the NAP system, the implementation might be a prerequisite for newly developed NAPs (e.g. via a specification sheet for an IT deployer) or an upgrade topic for existing NAPs (e.g., as a change request for an IT deployer).


 
## 2. When should I implement mobilityDCAT-AP?  

The official recommendation by the NAPCORE Steering Committee (SCOM of December 12, 2023) is formulated as follows:

**Recommendation to align your NAPs, at least during any upcoming upgrades/new developments, with mobilityDCAT-AP for metadata management.**

This means that an NAP operator is advised to implement the latest version of mobilityDCAT-AP, as soon as a NAP system is newly installed or is being upgraded. As the upgrade levels might vary (e.g., smaller vs. bigger upgrades), we recommend considering any upgrades that touch on (i.e., change or upgrade) the metadata model of a NAP system.


There are two main reasons to implement mobilityDCAT-AP as quickly as possible:

* to ensure harmonization and interoperability among NAPs
* to avoid having to re-contact data providers to ask them to fill out additional metadata elements (required by mobilityDCAT-AP) after their initial (non-conformant) data provision

However, critical implementation points are: (a) the compatibility of the NAP system with mobilityDCAT-AP, which can be established via an IT deployment, see question 1 above; and (b) the adaption of existing metadata entries towards mobilityDCAT-AP, see questions 5 and 6 below. 
  
## 3. Does mobilityDCAT-AP constitute the entire data model of the NAP metadata registry on a NAP?

No, NAP deployers can adopt metadata elements from mobilityDCAT-AP and/or add proprietary metadata elements. For example, a NAP deployer could make an optional mobilityDCAT-AP element mandatory. Or he/she could introduce an element that has not been defined by mobilityDCAT-AP, i.e., the metadata registry would be expanded with its own system-specific elements.

## 4. How do the mobilityDCAT-AP definitions affect the user experience on a data portal?   
 
Mostly via user interactions regarding the entry, search and lookup of dataset definitions (metadata) on a data portal system. Accordingly, many of the mobilityDCAT-AP elements will appear as elements of corresponding GUIs on the portal, such as “Create Dataset”, “Search for Dataset”, “Dataset Details” or similar. Thus, many properties from mobilityDCAT-AP (most likely those under the classes Dataset and Distribution) will appear at such GUI's, maybe with identical names (“Dataset title”) or synonymous names (“Dataset name”). 

An example mapping of elements of a GUI to elements of mobilityDCAT-AP is shown next.
The following figure shows a GUI called "Data offer details" for a [real dataset on the German NAP](https://mobilithek.info/offers/648509554457178112). This GUI pops up when a data seeker finds a dataset on the NAP registry and clicks on the button "Offer Details". The GUI reveals various metadata about this dataset, which have been provided by the corresponding publisher on the NAP. In the figure, the GUI is overlayed with green rectangles which refer to elements of mobilityDCAT-AP. In most cases, properties from class "[dcat:Dataset](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset)" are used. Some metadata do not have any rectangles, which means that the NAP system has some additional metadata beyond mobilityDCAT-AP definitions.

<img src="https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/blob/gh-pages/releases/figures/Properties_vs_GUI_elements_Wikipage_240130.png" width="800">

Moreover, the controlled vocabularies used for dataset and/or distribution properties (e.g. "mobilitydcatap:TransportMode") might be used to allow harmonised filtering over the available datasets, to allow a user to quickly find interesting datasets in a similar manner for all NAPs.  
  

## 5. How can I adopt mobilityDCAT-AP on my data portal, when there are already metadata entries which are not conformant with mobilityDCAT-AP?  
 
This depends on how the existing metadata entries are formatted. There are three constellations:

* If the metadata are already in a DCAT-AP-compatible format, it is easy to adapt to mobilityDCAT-AP via mappings and conversions, as mobilityDCAT-AP is reusing a lot of the DCAT-AP data model.  Notice that some common metadata software such as CKAN allows for DCAT-AP export, which might be taken as a baseline.  
* If the metadata are provided according to the Coordinated Metadata Catalogue (CMC), a mapping table to mobilityDCAT-AP is provided, see [the Annex B of the mobilityDCAT-AP specification](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#Mapping-to-Coordinated-Metadata-Catalogue).
* In the case of other or proprietary metadata formats, it is advised to carefully study the metadata elements proposed by mobilityDCAT-AP and try to map and convert the existing metadata towards the syntax and semantics of the mobilityDCAT-AP elements.

When talking about mapping and converting, different automated, semi-automated or manual methods might be applied. The method should be chosen based on effort and benefits. E.g., an automated mapping of a “free-text keyword” towards the “theme” property by mobilityDCAT-AP might be fast but error-prone in terms of semantics; on the other side, a manual, keyword-to-keyword mapping will take some time but is likely to provide the best semantic match.
  
## 6. How to map existing metadata to mobilityDCAT-AP?  

Once the internal metadata system of an NAP is adapted to mobilityDCAT-AP, the values populating the metadata fields should be mapped towards the new structure. We recommend that the NAP system does most of the mapping by itself. However, an external metadata provider (or data publisher) might be consulted when there is missing or ambiguous metadata. In such cases, we advise using a metadata update mechanism to do so. Many NAP systems offer a feature like “Update my metadata” or similar for registered metadata providers. And some NAPs even require metadata providers to confirm their metadata entries regularly. In the end, any missing information could be collected during the metadata update or confirmation process, to have a metadata entry according to mobilityDCAT-AP.
There might be some interim solutions for the time until missing metadata information is added. We recommend providing proxy information like “Information will be provided later” in the metadata entry, so the person reading the metadata is aware. An alternative is to work with default values. Please consider any ambiguous situations if a metadata field is not populated: did the metadata provider leave this field out on purpose? Or: did the system not allow for the population of this field (E.g., because the mapping of existing metadata is not yet done)? Try to make this clear to the metadata reader.
  
 
## 7. How do I handle metadata imported from other portals via harvesting?  
  
Indeed, many NAPs harvest metadata from other portals. Such metadata needs to be handled differently than metadata which is natively created by a NAP user. Again, some mapping and conversion are most likely needed for harvested metadata, see questions 3 and 4. However, these processes can be eased when the metadata entry on the original portal is as much as possible compatible with mobilityDCAT-AP. Some agreements between the original portal and the NAP are recommended, e.g., the original portal might restrict the usage of keywords describing a dataset, provide a mapping table of such keywords towards native elements of mobilityDCAT-AP, and do some automated mapping during the harvesting process. In an ideal situation, however, the other portal provides a mobilityDCAT-AP feed that the NAP can directly harvest without any incompatibilities.

## 8. Why does mobilityDCAT-AP not take over all classes and properties from the parallel DCAT-AP specification?  
  
mobilityDCAT-AP is reusing many of the DCAT-AP classes and properties. The selection of the reused classes and properties is based on the mobilityDCAT-AP Conceptual Model, defining essential metadata elements for NAPs and mobility data portals, see the documentation of the [Preparatory Activities](https://napcore.eu/providing-a-baseline-for-a-new-metadata-scheme-for-european-naps/). Thus, mobilityDCAT-AP is leaving out many classes/properties from the DCAT-AP model, also keeping the data model compact and avoiding the ambigous usage of semantically similar elements.

In our terminology, we speak of classes and properties "not used from DCAT-AP". A list of such classes and properties is provided in the specification as an [Annex "Classes and properties not used from DCAT-AP"](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#classes-and-properties-not-used-from-DCAT-AP), with additional notes on the reasoning and alternative approaches.

Please note that (even without "not used" elements) a mobilityDCAT-AP implementation is still fully compatible with the parallel DCAT-AP specification, as noted in the version notes. For example, mobilityDCAT-AP v3.0.0 is fully compatible with DCAT-AP v3.0.1. 

Still, deployers of mobilityDCAT-AP are free to add any classes/properties from the DCAT-AP data model (or even from other RDF vocabularies), even if they are not defined in mobilityDCAT-AP. In such case, a metadata provider would use an extended data model, which in return implies that a metadata receiver is able to interpret such an extended model.
  
## 9. How do I ensure a co-existence between mobilityDCAT-AP metadata and INSPIRE/geoDCAT-AP metadata?  

mobilityDCAT-AP is fully compatible with a parallel geoDCAT-AP specification, as noted in the version notes. For example, mobilityDCAT-AP v3.0.0 is fully compatible with geoDCAT-AP v3.0.0. This means that all restrictions from geoDCAT-AP apply. E.g., all mandatory elements from geoDCAT-AP are also mandatory in mobilityDCAT-AP. Further, some additions from geoDCAT are reused as additions in mobilityDCAT-AP. 

Altogether, a mobilityDCAT-AP implementation will address all conformance requirements, as stated by the parallel geoDCAT-specification.
No conformance is, however, guaranteed the other way around: a geoDCAT-AP implementation may not address all conformance requirements, as stated by the mobilityDCAT-AP. This is because mobilityDCAT-AP is a little stricter, e.g., imposing some additional mandatory properties.

The following constellations may occur:
* A metadata provider conforms to mobilityDCAT-AP. This provider will also conform to geoDCAT-AP (and DCAT-AP).
* A metadata provider conforms to mobilityDCAT-AP, but adds additional classes/properties from geoDCAT-AP (not defined by mobilityDCAT-AP). This provider will still also conform to geoDCAT-AP (and DCAT-AP). However, this results in an extended data model, which implies the metadata receiver must be able to interpret such an extended model (similar to the last comment in the previous section). 
* A metadata provider conforms to geoDCAT-AP. This provider will also conform to mobilityDCAT-AP, but ONLY IF all restrictions by mobilityDCAT-AP (e.g., usage of all mandatory properties) are adhered to.

## 10. Are all elements from mobilityDCAT-AP data model exposed to external users of the NAP, such as data seekers?  
 
No, even if all elements from mobilityDCAT-AP are meant to be exchanged, it does not need they be explicitly visible to external users. For example, the information about the contact point for a specific dataset may contain an email address. The NAP deployer may stipulate that such contact information remains restricted or even anonymous. Thus, the NAP deployer might impose visibility constraints regarding the exposure of such information to external users. However, mobilityDCAT-AP does not prescribe visibility constraints.


## 11. What does a mobilityDCAT-AP-compliant data structure look like? 

The data structure is important when querying and exporting metadata, as hosted on the data portal, in a machine-readable format (see the [section on functionalities](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-1:-Introduction-and-Overview#10-how-does-mobilitydcat-ap-affect-the-functionalities-of-a-nap)). 

Corresponding data should be formatted following the serialization files, as published by mobilityDCAT-AP on the release page. These files are provided in a [RDF/XML](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/serialisationFiles/mobilitydcat-ap.rdf), [Turtle](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/serialisationFiles/mobilitydcat-ap.ttl), and [JSON-LD](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/serialisationFiles/mobilitydcat-ap.jsonld) syntax.

Following the definitions of mandatory classes in the mobilityDCAT-AP data model, a fully-compliant data structure should contain the information on one instance of the class [Catalogue](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#catalogue), at least one instance of the class [Catalogue Record](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#catalogue-record), and instances of the corresponding classes [Dataset](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset) and [Distribution](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution). These four classes correspond to the four central classes by the mobilityDCAT-AP data model, as noted in the [model overview](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#overview). 

In practice, the files should correspond to the content of a query from an NAP system, e.g., when only one dataset is queried, the information under the corresponding instances of the Dataset and Distribution classes should be communicated. In contrast, when the entire metadata registry is queried, all information from all instances of all four classes should be communicated.


## 12. What is the minimum population of mobilityDCAT-AP-compliant data?

As stated above, a file compliant with mobilityDCAT-AP should contain all the classes defined as mandatory by the mobilityDCAT-AP specification. For all these classes, any mandatory properties must also be populated. These mandatory properties can be identified in the [Reference of Classes and Properties](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#all-classes-and-properties). 

The minimum class/property populations are also visualised as a UML diagram, see [section 2.2 mobilityDCAT-AP Overview](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#overview) and explained as example files, see [Appendix C (mobilityDCAT-AP example populations)](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#examples).


## 13. Are there any example or test files with metadata descriptions compliant to mobilityDCAT-AP?

Yes, there is a set of example files, see [Appendix C (mobilityDCAT-AP example populations)](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#examples). This set contains a regular and minimum population of metadata elements for an exemplary NAP data offer, each provided in RDF/XML and TTL serialisations. 

There is also a [mobilityDCAT-AP Generator Tool](https://mobilitydcat-ap.github.io/mobilitydcatap-ui/) where you can generate test files on your own! In this tool, you enter some metadata elements manually, click on "Generate" and receive a TTL file compliant with mobilityDCAT-AP. Please note that only a few elements of mobilityDCAT-AP are covered here, but the generated metadata are complaint with the minimum profile required by mobilityDCAT-AP. Thanks to our partner [Cefriel](https://www.cefriel.com/?lang=en) for providing this tool. 

<img src="https://github.com/user-attachments/assets/c16ffe27-7b08-476a-8127-8e6b74770af0" width="1000">

## 14. How can I validate if my data is mobilityDCAT-AP-compliant?

We have produced an [extra Wiki chapter about validation](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-4:-Validating-mobilityDCAT%E2%80%90AP-via-SHACL), have a look! 



## 15. What should I do, if my NAP is already using a Controlled Vocabulary, that is different to the Vocabularies defined by mobilityDCAT-AP?
 
Some existing NAPs use native Controlled Vocabularies, due to legacy systems, e.g., based on the Coordinated Metadata Catalogue.
These native Vocabularies might be different to the [official Controlled Vocabularies by mobilityDCAT-AP](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used). E.g., there might be differently named values, differently clustered values, or additional values.

A first step is to check if the legacy vocabulary can be mapped and converted to the [official Controlled Vocabularies by mobilityDCAT-AP](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used).
For the mapping, the same guidance is given as for the entire metadata model, see [above](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-2:-Recommendations-for-the-deployment-of-mobilityDCAT%E2%80%90AP#6-how-to-do-the-mapping-of-existing-metadata-towards-mobilitydcat-ap)

However, there might be also plausible reasons, why a NAP system wants to use a "variant of a Controlled Vocabulary", comparing to the [official Controlled Vocabularies by mobilityDCAT-AP](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used). Such variants might make sense, when a mapping/conversion does not seem fuitful.

For such cases, the NAP operators are asked to send a proposal of such a "variant of Controlled Vocabulary" to the author team of mobilityDCAT-AP.
The author team will do the following:
* Check if the alternative Vocabulary is affiliated with one of the official Vocabularies.
* If the check is positive:
* The author team will produce an RDF-compliant representation of the alternative Vocabulary.
* The author team will publish this alternative as a variant of an official Vocabulary. (e.g.,. there might be a variant of https://w3id.org/mobilitydcat-ap/mobility-theme/1.0.0 like this:  https://w3id.org/mobilitydcat-ap/mobility-theme/AT_Variant_1.0.0)
* For each value under the variant, references will be made to the official vocabulary using the SKOS language (e.g., via properties “skos:semanticRelation” etc.).

This way, the alternative vocabulary will be equally hosted as any official vocabulary (under the mobilityDCAT-AP vocabulary repository), allowing RDF retrieving, parsing between vocabularies, etc.

As an alternative, an alternative Controlled Vocabulary can be also hosted on the NAP system.
(Remember that in the RDF world, it doesn’t matter where an RDF vocabulary is hosted, as long as the IRIs are persistent and referenceable.)
Still, any alternative Controlled Vocabularies should be sent to the mobilityDCAT-AP author team for review.

<!--
## Placeholders (to be populated later)
 
concrete deployment examples/step-by-step instructions/code snippets, e.g., based on CKAN (Petr)

what to do if a portal hosts both transport and non-transport data? (Hilde)
-->

