Authors: Peter Lubrich / Eva Thelisson

## 1. What is mobilityDCAT-AP?  
  
mobilityDCAT-AP is a formal metadata specification for mobility data portals as an extension of DCAT-AP. A metadata specification (as any data specification) contains a model with definitions of the syntax and semantics for various data elements, and on how these data elements relate to each other. This way, mobilityDCAT-AP provides precise and unambiguous metadata designations for any mobility-related data offerings, facilitating harmonised, platform-independent metadata descriptions in both human-readable and machine-readable formats.

The latest version of the mobilityDCAT-AP is available at:
https://w3id.org/mobilitydcat-ap/releases/

This work has been carried out in the context of NAPCORE, an EU-cofunded Programme Support Action under the Grant Agreement No MOVE/B4/SUB/2020-123/SI2.852232. [NAPCORE (National Access Point Coordination Organisation for Europe)](https://napcore.eu/) forms an organisation to coordinate and harmonise more than 30 mobility data platforms across Europe. 


## 2. How does mobilityDCAT-AP affect the functionalities of a mobility data portal?

First, mobilityDCAT-AP might be the baseline of the data model of the metadata registry on a portal system. This means that the internal data model (in a specific IT platform) can be derived from the (platform-agnostic) data model defined by mobilityDCAT-AP.

Second, mobilityDCAT-AP will affect any user interactions on a portal system which have to do with the above-mentioned data model. This has to do with the entry, search and look of dataset descriptions (the so-called metadata). Accordingly, many of the mobilityDCAT-AP elements will appear as elements of corresponding GUIs on the NAP platform, such as “Create Dataset”, “Search for Dataset”, “Look up Dataset” or similar. Thus, many properties from mobilityDCAT-AP (most-likely those under the classes Dataset and Distribution) will appear at such GUIs, maybe with identical names (“Dataset title”) or synonymous names (“Dataset name”).  
More details on the GUI relevance, including a GUI example, are shown in [section 2](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-2:-Recommendations-for-the-deployment-of-mobilityDCAT%E2%80%90AP#4-how-do-the-mobilitydcat-ap-definitions-affect-the-user-experience-on-a-data-portal).

Third, mobilityDCAT-AP might be used as a format template when exporting metadata from the portal in a machine-readable format e.g., via an API or a harvesting mechanism. This is the basic function when exchanging metadata between NAPs or other portals in an interoperable manner. 

## 3. Why is mobilityDCAT-AP useful?
  
There are various benefits for deploying mobilityDCAT-AP:

* **To foster the discoverability and interoperability of metadata information on NAPs and mobility data portals:** mobilityDCAT-AP enables different data assets from different actors in the mobility system to be discoverable and accessible via internet portals. Note that such portals have been developed all over the world in recent years. They often have specific spatial or thematic coverage e.g., providing public-transport timetable data for a specific region. In addition, legal obligations, such as those established at EU Level like the ITS- Directive and its Delegated Acts mandate the creation and population of such portals in the ITS domain. In terms of metadata, one of the main functions of these portals is that mobility data is offered by data providers, and can be found, assessed and reused by data users. All these functions can be supported by proper metadata descriptions based on mobilityDCAT-AP.

* **To enable automated and electronic metadata exchange, also outside the NAP system:** While the NAP domain was maybe an “isolated” one in the past, there are more and more use cases for metadata exchange. These use cases include a merging of metadata from individual NAPs (maybe resulting in a form of a European Access Point), building a coherent data landscape within a Member State (maybe by connecting NAPs with Open Data and Government Data portals), and taking on latest technologies for metadata retrieval (particularly semantic technologies). mobilityDCAT-AP provides the baseline for such exchange mechanisms.
* **To save efforts for building a proprietary metadata model:** Such model needs to be conceptually and logically developed by a NAP operator/deployer anyway. mobilityDCAT-AP provides a conceptual and logical blueprint (via a conceptual model) and even a serialisation (as downloadable data schemes to be reused by a NAP database).
* **To take advantage of the ongoing maintenance cycles of mobilityDCAT-AP and its close relationship with the super specifications DCAT-AP and DCAT:** This will ensure that a NAP metadata model when following closely any mobilityDCAT-AP updates, stays up-to-date with any progress in a wider community of metadata stakeholders.


## 4. Why is metadata a key factor in the mobility data ecosystem?

The mobility data ecosystem consists of different elements that complement and relate to each other. For example, a single dataset may be bound to a single use case or a single geographical region. To get a complete picture, multiple data sources from multiple portals may need to be combined. However, handling multiple data sources requires that the corresponding metadata are interoperable in terms of semantics and syntax. Interoperability depends on domain-specific metadata specifications or standards. They aim to provide an agreed and uniform way of describing metadata, regardless of the metadata origin or user. They precise formal structures, vocabularies and agreements on their use. Another driver is the need for efficient ways of storing and sharing metadata, giving a key role to Resource Description Framework (RDF), which is also a prerequisite for Linked Data and Semantic Web concepts. As a result, many of the established metadata standards and specifications are based on RDF.

Recommended literature on that manner is [Understanding Metadata: What Is Metadata, and What Is It For? (Riley, J.)](https://www.niso.org/publications/understanding-metadata-2017) and [Introduction to Metadata (M. Baca, ed.)](https://www.getty.edu/publications/intrometadata/).

Unlike in other domains, a well-maintained and community-based metadata specification for the wider mobility domain had not been established yet. With such specification, an agreed usage of metadata among different portals, easier access to mobility data, improved interoperability in the mobility data eco-system, and the leveraging of semantic technologies are envisioned. In addition, the Resource Description Framework (RDF) as a de-facto standard for metadata, is applied to model the metadata vocabulary. mobilityDCAT-AP is filling this gap, with a phased development process and long-lasting maintenance structure, involving the deployer and user community of NAPs and other mobility portals.

mobilityDCAT-AP establishes a common understanding of relevant metadata aspects in the context of mobility data. It includes generic metadata aspects (valid for any data portals) as well as mobility-specific aspects (valid only for mobility data portals). The following figure shows such relevant metadata aspects on an aggregated level. These aspects are detailed out as part of the data model of mobilityDCAT-AP.

<img src="https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/blob/gh-pages/releases/figures/Metadata%20overview_wikipage_240328.png" width="500">

## 5. What is the Resource Description Framework (RDF) Vocabulary?

RDF data representations are based on a data model architecture that includes classes and properties. As mobilityDCAT-AP is planned as an extension to DCAT-AP, the first step was to check if and how existing elements from the general DCAT-AP vocabulary correspond to the elements of the conceptual model for the mobility metadata. In fact, many existing elements could be reused, although some definitions and usage notes had to be rewritten, and some obligation levels had to be changed. Further, additional classes and properties from other vocabularies were incorporated. For example, the quality description of a data offer, being an essential aspect to be provided via metadata, was considered by reusing the established [Data Quality Vocabulary (DQV)](https://content.iospress.com/articles/semantic-web/sw200382), which is another RDF vocabulary.
In cases where neither DCAT-AP nor any other known RDF vocabulary provided applicable elements, mobilityDCAT-AP added its own vocabulary elements. These additions aim at capturing some specific characteristics and features of mobility data. This is done by creating a separate namespace “mobilitydcatap:” and individual class/property declarations. Among other things, a property “mobilitydcatap:transportMode” has been introduced this way. mobilityDCAT-AP has also removed some optional properties from DCAT-AP. The reason for this is the rather broad scope of DCAT-AP, and the aim to keep the vocabulary size of mobilityDCAT-AP as compact as possible.

Some of the vocabulary elements are restricted in such a way that the possible expressions of the vocabulary are bound to predefined value lists. Such value lists are stored under Controlled Vocabularies. For example, the Controlled Vocabulary of the above-mentioned property “mobilitydcatap:transportMode” contains the values “car, truck, bike, pedestrian, etc.”. Such predefinitions aim at the unambiguous use of frequently used terms. In addition, Controlled Vocabularies are also expressed as RDF vocabularies and allow interoperable processing. For example, a Controlled Vocabulary could be provided in multilingual versions. mobilityDCAT-AP provides a [list of Controlled Vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used) to be used under affected properties. Some of these are reused from other specifications, some are newly introduced by mobilityDCAT-AP.

## 6. What is the background of mobilityDCAT-AP? 

mobilityDCAT-AP is a project by a dedicated [Working Group within the EU-funded project NAPCORE](https://napcore.eu/metadata/). 

NAPCORE is an EU-cofunded Programme Support Action under the GRANT AGREEMENT No MOVE/B4/SUB/2020-123/SI2.852232. This Programme Support Action aims at supporting the implementation of Delegated Regulations under [EC-ITS-Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32010L0040), focusing on making infrastructure, safety, traffic, and travel data accurate and accessible to various user types, such as transport authorities or service providers through NAPs. It aims to stimulate and promote the coordinated provision of Intelligent Transport Systems (ITS) data through NAPs, thereby enhancing the quality of services that are based on this data.
This project started in April 2021 and continue runs 30.06.2025. A follow-up project which will continue to maintain mobilityDCAT-AP from mid 2025 is being set up.

This Working Group been tasked with defining and maintaining a common metadata schema for all NAPs in Europe and other mobility data portals.

Starting from the analysis of the European recommendations for the interoperability of data catalogues, the Working Group has defined a roadmap for the design, implementation and publication of the metadata schema.

As a starting point, the Working Group defined a roadmap for the design, implementation and publication of the envisaged metadata specification. The roadmap is explained in detail at [NAPCORE-Metadata-preparatory-activities](https://napcore.eu/providing-a-baseline-for-a-new-metadata-scheme-for-european-naps/). It consists of five key steps:
1. gathering of requirements from experts and mobility-data stakeholders,
2. definition of a conceptual model, translating the before-formulated requirements into a technology-independent data structure, focusing on essential information about a mobility data offering on a data portal, and analysing common practice in NAPs (National Access Points) and other mobility portals, harmonisation exercises, and feedback from experts,
3. implementation of the conceptual model as a formal metadata specification called mobilityDCAT-AP, linking to established metadata specifications, particularly DCAT-AP,
4. documentation of the scheme and provision of guidelines, and 
5. hosting and publication of all outputs. 

Following its initial release in the summer of 2023, this specification has been promoted for wide-scale usage in mobility data portals. To ensure its acceptance and sustainability, continous maintenance, governance and support procedures have been established. 

The collaborators of mobilityDCAT-AP are named in the [Acknowledgements](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#ack).

The working process, concrete deliverables and future prospects of this Working Group are regularly communicated via the [NAPCORE website](https://napcore.eu/) and the [LinkedIn Channel](https://www.linkedin.com/groups/12432452/).

## 7. How can I raise questions and issues about mobilityDCAT-AP?

User support is provided via a dedicated GitHub repository where users can interact with the editors, for example by raising questions and issues.
There is also online documentation of the mobilityDCAT-AP specification, including a human-readable vocabulary description, a set of usage notes, a set of machine-readable serialisation formats to allow IT systems process the vocabulary, and schemas for automated conformance validation. 

Any problems encountered or suggestions for new functionalities can be submitted as [issues on the mobilityDCAT-AP repository on GitHub](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/issues). A short guideline for submitting issues can be found at [SEMICeu/DCAT-AP/wiki/Submission-guidelines](https://github.com/SEMICeu/DCAT-AP/wiki/Submission-guidelines).


## 8. How is mobilityDCAT-AP governed and maintained?

The Metadata group of the NAPCORE consortium takes care of governance and maintenance within the NAPCORE runtime. 

To do so, a [Governance and Maintenance concept for mobilityDCAT-AP](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/blob/gh-pages/Governance%20and%20maintenance%20concept/NAPCORE%20Governance%20and%20Maintenace%20of%20mobilityDCAT-AP_Milestone%20M4.4.2_240412.pdf) has been elaborated. This concept defines actors and processes dealing with issue-tracking and update cycles for the mobilityDCAT-AP releases, among others. It mainly follows the [Change and Release Management Policy for DCAT-AP](https://joinup.ec.europa.eu/sites/default/files/document/2017-12/Change%20and%20Release%20Management%20Policy%20for%20DCAT-AP%20v1.0.pdf). The basic idea is to align the frameworks of mobilityDCAT-AP management with the overarching DCAT-AP management. In this scenario, focus will be on changes within mobilityDCAT-AP while leveraging the overarching management organization for changes at the higher DCAT-AP level. 


## 9. How will mobilityDCAT-AP cope with changes to DCAT-AP?

The initial version of mobilityDCAT-AP, v1.0.0 is based on DCAT-AP v2.0.1. In the future, consecutive versions of the specification will be upgraded to be compliant with [DCAT-AP v3](https://semiceu.github.io/DCAT-AP/releases/3.0.0/). The timing of this will be decided by the [long-term governing structure](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-1:-Introduction-and-Overview#9-how-is-mobilitydcat-ap-governed-and-maintained) of mobilityDCAT-AP. 

However, it is important to note that DCAT-AP 3 maintains the DCAT-AP namespace as its terms preserve backward compatibility with DCAT-AP 2. DCAT-AP 3 relaxes constraints and adds new classes and properties, but these changes do not break the definition of previous terms.

## 10. Is anyone already implementing or deploying mobilityDCAT-AP in real NAP or other platform systems?

The NAPCORE team is maintaining a list of NAP actors, that are interested in and/or in preparation/testing phase to implementing mobilityDCAT-AP in their systems. This [overview of mobilityDCAT-AP adopters](https://github.com/mobilityDCAT-AP/adopters) lists these actors including their contact information. Any interested parties are invited to reach out to these actors to exchange questions or learn best practices.

## 11. Is mobilityDCAT-AP related to any formal standard organisations like CEN/ISO?

mobilityDCAT-AP is building upon other metadata frameworks, in particular DCAT and DCAT-AP. [DCAT (Data Catalog Vocabulary)](https://www.w3.org/TR/vocab-dcat-3/) is a so-called web standard by the W3C (World Wide Web Consortium) and thus an original component of the WWW infrastructure. [DCAT-AP](https://semiceu.github.io/DCAT-AP/releases/3.0.1/) is an application profile of DCAT for Open Data Portals in Europe. It is governed by the [EC Interoperable Europe](https://interoperable-europe.ec.europa.eu/) initiative, which is supporting E-Government deployments in the EU. In summary, mobilityDCAT-AP as such is not maintained by formal standard organisations like CEN/ISO, but is closely related to parallel standard/specification activities in the WWW and E-Government domains.

The NAPCORE team is maintaining a list of NAP actors, that are interested in and/or in preparation/testing phase to implementing mobilityDCAT-AP in their systems. This [overview of mobilityDCAT-AP adopters](https://github.com/mobilityDCAT-AP/adopters) lists these actors including their contact information. Any interested parties are invited to reach out to these actors to exchange questions or learn best practices.

## 12. Are there any technical articles about mobilityDCAT-AP where I can find more details?

Yes, we are regularly contributing to conferences where we publish technical articles. Here is a selection:

* Scrocca, M. et al. (2022): Towards napDCAT-AP: Roadmap and Requirements for a Transportation Metadata Specification. 18th International Conference on Semantic Systems (SEMANTiCS 2022), 2022, Vienna, Austria. [Link](https://ceur-ws.org/Vol-3235/paper22.pdf)

* Lubrich, P., et al. (2024): Enhancing accessibility and interoperability of mobility data: mobilityDCAT-AP, a metadata specification for mobility data portals. 10th TRA Conference, 2024, Dublin, Ireland. [Link](https://doi.org/10.1007/978-3-032-06763-0_43)

* Scrocca, M., et al. (2025): mobilityDCAT-AP: a Metadata Specification for Enhanced Cross-border Mobility Data Sharing. 22nd European Semantic Web Conference, ESWC 2025 Portoroz, Slovenia. [Link](https://link.springer.com/chapter/10.1007/978-3-031-94578-6_13)
