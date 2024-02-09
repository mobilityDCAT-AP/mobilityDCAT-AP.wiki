Authors: Peter Lubrich / Eva Thelisson

## 1. What is mobilityDCAT-AP?  
Unlike in other domains, a structured and community-based metadata for the wider mobility domain had not been established yet. With such specification, an agreed usage of metadata among different portals, easier access to mobility data, improved interoperability in the mobility data eco-system, and the leveraging of semantic technologies are envisioned. In addition, the Resource Description Framework (RDF) as a de-facto standard for metadata, is applied to model the metadata vocabulary. The Metadata Guideline clarifies the overall goals, previous works on metadata specification and harmonisation, the working process, concrete deliverables and future prospects of mobilityDCAT-AP.
  
mobilityDCAT-AP is an initiative of the [NAPCORE (National Access Point Coordination Organisation for Europe)](https://napcore.eu/), a formed organisation to coordinate and harmonise more than 30 mobility data platforms across Europe.

mobilityDCAT-AP is a formal metadata specification for mobility data portals as an extension of DCAT-AP. A metadata specification (as any data specification) is a pure model with syntax and semantics definitions for data to be communicated. The elements of this conceptual model were then mapped to corresponding RDF elements (see point 5). 

The latest version of the mobilityDCAT-AP is available at:

https://w3id.org/mobilitydcat-ap/releases/

This work has been carried out in the context of NAPCORE, an EU-cofunded Programme Support Action under the Grant Agreement No MOVE/B4/SUB/2020-123/SI2.852232.  

## 2. Why is mobilityDCAT-AP useful?
  
A formal metadata specification like mobilityDCAT-AP may foster interoperability and mobility data exchange among mobility data portals. It will also enable different data assets from different actors in the mobility system to be discoverable and accessible via Internet portals for mobility data. These portals have been developed all over the world in recent years. They often have specific spatial or thematic coverage e.g., providing public-transport timetable data for a specific region. In addition, legal obligations, such as those established at EU Level like the ITS- Directive and its Delegated Acts mandate the creation and population of such portals for enabling data exchanges. One scenario could be that mobility data is offered on a data portal, and is intended to be found, assessed and reused by data users. 

## 3. Why are metadata useful?

Metadata can help understanding the features and options of corresponding data, especially in complex and ever-changing ITS environments [2]. Thus, mobilityDCAT-AP structures and harmonises data descriptions with a formal metadata specification. This specification provides precise and unambiguous metadata designations for any mobility related data offerings, facilitating harmonised, platform-independent metadata descriptions both in human-readable and machine-readable formats.

## 4. Why is interoperability a key factor in the mobility data ecosystem ?

The mobility data ecosystem consists of different elements that complement and relate to each other. For example, a single dataset may be bound to a single use case or a single geographical region. To get a complete picture, multiple data sources from multiple portals may need to be combined. However, handling multiple data sources requires that the corresponding metadata are interoperable in terms of semantics and syntax. Interoperability depends on domain-specific metadata specifications or standards. They aim to provide an agreed and uniform way of describing metadata, regardless of the metadata origin or user. They precise formal structures, vocabularies and agreements on their use. Another driver is the need for efficient ways of storing and sharing metadata, giving a key role to Resource Description Framework (RDF), which is also a prerequisite for Linked Data and Semantic Web concepts. As a result, many of the established metadata standards and specifications are based on RDF.

Recommended literature on that manner is found in [Understanding Metadata: What Is Metadata, and What Is It For? (Riley, J.)](https://www.niso.org/publications/understanding-metadata-2017) and [Introduction to Metadata (M. Baca, ed.)](https://www.getty.edu/publications/intrometadata/)

## 5. What is the Resource Description Framework (RDF) Vocabulary?

RDF data representations are based on a data model architecture that includes classes and properties. As mobilityDCAT-AP is planned as an extension to DCAT-AP, the first step was to check if and how existing elements from the general DCAT-AP vocabulary correspond to the elements of the conceptual model for the mobility metadata. In fact, many existing elements could be reused, although some definitions and usage notes had to be rewritten, and some obligation levels had to be changed. Further, additional classes and properties from other vocabularies were incorporated. For example, the quality description of a data offer, being an essential aspect to be provided via metadata, was considered by reusing the established Data Quality Vocabulary [16], which is another RDF vocabulary.
In cases where neither DCAT-AP nor any other known RDF vocabulary provided applicable elements, mobilityDCAT-AP added its own vocabulary elements. These additions aim at capturing some specific characteristics and features of mobility data. This is done by creating a separate namespace “mobilitydcatap:” and individual class/property declarations. Among other things, a property “mobilitydcatap:transportMode” has been introduced this way. mobilityDCAT-AP has also removed some optional properties from DCAT-AP. The reason for this is the rather broad scope of DCAT-AP, and the aim to keep the vocabulary size of mobilityDCAT-AP as compact as possible.

The final data model, comprising all RDF elements representing the conceptual model, was visualized as a Unified Modelling Language (UML) diagram.

Four central classes represent a hierarchical concept, when describing metadata via mobilityDCAT-AP. Firstly, the Catalogue as such is described, i.e., being the metadata register in a data portal. Secondly, there is the Catalogue Record, which describes the metadata entry, including its publication date. Thirdly, the Dataset is described. In fact, most metadata elements are covered here, including the content theme, the spatial and temporal context, quality information and others. Finally, the distribution describes a technical and organisational way to access the Dataset. In addition to the data format (e.g., a machine-readable syntax standard), the licensing terms are described here. Some additional classes (not shown above) act to support these general classes.

Some of the vocabulary elements are restricted in such a way that the possible expressions of the vocabulary are bound to predefined value lists. Such value lists are stored under Controlled Vocabularies. For example, the Controlled Vocabulary of the above-mentioned property “mobilitydcatap:transportMode” contains the values “car, truck, bike, pedestrian, etc.”. Such predefinitions aim at the unambiguous use of frequently used terms. In addition, Controlled Vocabularies are also expressed as RDF vocabularies and allow interoperable processing. For example, a Controlled Vocabulary could be provided in multilingual versions.

## 6. What is the history of mobilityDCAT-AP? 

As a starting point, the NAPCORE Metadata Working Group defined a roadmap for the design, implementation and publication of the envisaged metadata specification. A first action was a detailed requirement analysis involving experts and mobility-data stakeholders. Based on this, a conceptual model was developed, which translates the before-formulated requirements into a technology-independent data structure. We focused on essential information about a mobility data offering on a data portal, and analysed common practice in NAPs (National Access Points) and other mobility portals, harmonisation exercises, and feedback from experts. Fig. 1 shows an aggregated view of the essential aspects identified.

(Refer to start of ReSpec page)  

## 7. Who are the authors of mobilityDCAT-AP?

mobilityDCAT-AP is a project resulting from the European project NAPCORE. NAPCORE aims at create a coordination mechanisms among member states to foster data exchange on mobility in Europe. This project started in April 2021 and continue until 31.12.2024.
 
The collaborators of mobilityDCAT-AP are named in the [Acknowledgements](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#ack)

## 8. How can I raise questions and issues abut mobilityDCAT-AP?

User support is provided via a dedicated GitHub repository where users can interact with the editors, for example by raising questions and issues.
There is also an online documentation of the mobilityDCAT-AP specification, including a human-readable vocabulary description, a set of usage notes, a set of machine-readable serialisation formats to allow IT systems process the vocabulary, and schemas for automated conformance validation. 

Any problems encountered or suggestions for new functionalities can be submitted as [issues on the mobilityDCAT-AP repository on GitHub](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/issues). A short guideline for submitting issues can be found at [SEMICeu/DCAT-AP/wiki/Submission-guidelines](https://github.com/SEMICeu/DCAT-AP/wiki/Submission-guidelines).


## 9. How is mobilityDCAT-AP governed and maintained?

The first releases of mobilityDCAT-AP have been provided within the NAPCORE project. Thus, the Metadata group of the NAPCORE consortium takes care of governance and maintenance within the NAPCORE runtime. After an initial release (version 1.0.0) in October 2023, minor upgrades (version 1.0.1) are exptected in 2024/2025. Such minor updates will adress wording and layout improvements, or obvious mistakes in the model (i.e., class, property, or vocabulary) definitions.

For the long term, i.e., after NAPCORE, a governance concept is being elaborated. This concept defines actors and processes dealing with issue-tracking and update cycles for the mobilityDCAT-AP releases, among others. It mainly follows the [Change and Release Management Policy for DCAT-AP](https://joinup.ec.europa.eu/sites/default/files/document/2017-12/Change%20and%20Release%20Management%20Policy%20for%20DCAT-AP%20v1.0.pdf). The basic idea is to align the frameworks of mobilityDCAT-AP management with the overarching DCAT-AP management. In this scenario, focus will be on changes within mobilityDCAT-AP while leveraging the overarching management organization for changes at the higher DCAT-AP level. The governance concept will be soon published on the NAPCORE website.

## 10. How does mobilityDCAT-AP affect the functionalities of a NAP?

First, mobilityDCAT-AP might be the baseline of the data model of the metadata registry on a NAP system.  

Second, mobilityDCAT-AP will affect any user interactions on a NAP system, which have to do with the above-mentioned data model. This has to do with the entry, search and look of dataset descriptions (the so-called metadata). Accordingly, many of the mobilityDCAT-AP elements will appear as elements of corresponding GUIs on the NAP platform, such as “Create Dataset”, “Search for Dataset”, “Look up Dataset” or similar. Thus, many properties from mobilityDCAT-AP (most-likely those under the classes Dataset and Distribution) will appear at such GUIs, maybe with identical names (“Dataset title”) or synonymous names (“Dataset name”).  

The following figure shows a GUI called "Data offer details" for a real dataset  on the German NAP. This dataset can be seen [here](https://mobilithek.info/offers/648509554457178112). This GUI pops up when a data seeker finds dataset this on the NAP registry, and clicks on a button "Offer Details". The GUI reveals various metadata about this dataset, which have been provided by the corresponding publisher on the NAP. In the figure, the GUI is overlayed with green rectangles which refer to elements of mobilityDCAT-AP. In most cases, properties from class "[dcat:Dataset](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset)" are used. Some metadata do not have any rectangles, which means that the NAP system has some additional metadata beyond mobilityDCAT-AP definitions.

<img src="https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/blob/gh-pages/releases/figures/240130_Figure_for_Wikipage_properties_vs_GUI_elements.png" width="800">


Third, mobilityDCAT-AP might be used as a format template when exporting metadata from NAP in a machine-readable format e.g., via an API or a harvesting mechanism. This is the basic function when exchanging metadata between NAPs or other portals in an interoperable manner. 


## 11. Does mobilityDCAT-AP constitute the entire data model of the NAP metadata registry on a NAP?

No, NAP deployers can adopt metadata elements from mobilityDCAT-AP and/or add proprietary metadata elements. For example, an NAP deployer could make an optional mobilityDCAT-AP element mandatory. Or they could introduce an element that has not been defined by mobilityDCAT-AP, see also question xxx. 

## 12. How will mobilityDCAT-AP cope with changes to DCAT-AP?

The initial version of mobilityDCAT-AP, v1.0.0 is based on DCAT-AP v2.0.1. In the future, consecutive versions of the specification will be upgraded to be compliant with [DCAT-AP v3](https://semiceu.github.io/DCAT-AP/releases/3.0.0/). The timing of this will be decided by the [long-term governing structure](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-1:-Introduction-and-Overview#9-how-is-mobilitydcat-ap-governed-and-maintained) of mobilityDCAT-AP. 

However, it is important to note that DCAT-AP 3 maintains the DCAT-AP namespace as its terms preserve backward compatibility with DCAT-AP 2. DCAT-AP 3 relaxes constraints and adds new classes and properties, but these changes do not break the definition of previous terms.

## 13. Is anyone already implementing or deploying mobilityDCAT-AP in real NAP/data platform systems?

The NAPCORE team is maintaining a list of NAP actors, that are interested in and/or in preparation/testing phase to implementing mobilityDCAT-AP in their systems. This [overview of mobilityDCAT-AP adopters](https://github.com/mobilityDCAT-AP/adopters) lists these actors including theuir contact information. Any interested parties are invited to reach out to these actors, to exchange questions or best practices.
