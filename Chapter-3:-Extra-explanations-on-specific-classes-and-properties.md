# 1. Mobility Data Theme

Author: Peter Lubrich

The Mobility Data Theme is used in mobilityDCAT-AP for the describing the mobility-related theme (i.e., a specific subject, category, or type) of the delivered content of a dataset via property [mobilitydcatap:mobilityTheme](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-mobility-theme).

This property is expressed via a Controlled Vocabulary. There are some usage notes under [mobilitydcatap:mobilityTheme](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-mobility-theme) giving some recommendations on how to use the Controlled Vocabulary, and as well affiliated properties such as [dcat:theme](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-category) and [dcat:keyword](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-keyword). These recommendations are concretised next:

The Controlled Vocabulary is a pre-defined list of possible mobility-related themes. It was created as a native [Vocabulary "Mobility Theme"](https://mobilitydcat-ap.github.io/controlled-vocabularies/mobility-theme/latest/index.html#/) by mobilityDCAT-AP. It is using a two-hierarchy category description: “Data content category” (mandatory) and “Data content sub-category” (optional). This means the data provider would select one generic option of a “Data content category” first, and then optionally concretise this with one or more options of “Data content sub-category”. 

The setting up of this Vocabulary was quite challenging. It should be extensive, logical and practical, and at the same time allow references to the applicable EC Delegated Regulations, as one purpose of NAPs is to allow data provisioning according to these Regulations. The data categories listed in these Regulations have been analysed as a potential Vocabulary basis. However, it was found that the listing and clustering of data categories based on the EC Delegated Regulations is not the best template to be used in NAPs and other data portals. Thus, the defined [Vocabulary "Mobility Theme"](https://mobilitydcat-ap.github.io/controlled-vocabularies/mobility-theme/latest/index.html#/) follows a different approach: it is rather content-based (looking at possible contents of mobility data), than regulation-based (looking at a legislature act). It still contains all data categories by the EC Delegated Regulations, but with a different structure, some rewordings and additional categories.

Portal deployers who face issues with Controlled Vocabularies which are already deployed on their systems, but are different to the official Vocabularies defined by mobilityDCAT-AP, should read the [section about alternative Controlled Vocabularies](https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/wiki/Chapter-2:-Recommendations-for-the-deployment-of-mobilityDCAT%E2%80%90AP#12-what-should-i-do-if-my-nap-is-already-using-a-controlled-vocabulary-that-is-different-to-the-vocabularies-defined-by-mobilitydcat-ap).

# 2. Reference of a data set to EC Delegated Regulations and other legislature

Author: Peter Lubrich

Portal deployers who wish to have a reference between a data set and an EC Delegated Regulation (or other legislature), might do so in two ways:

* Explicitely via property [<code>dcatap:applicableLegislation</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-applicable-legislation) on the dataset level.

* Implicitely by linking from property [<code>mobilitydcatap:mobilityTheme</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-mobility-theme) to a EC Delegated Regulation. This is done by linking the [controlled vocabulary "Mobility Theme"](https://mobilitydcat-ap.github.io/controlled-vocabularies/mobility-theme/latest/index.html#/) related to this property and the applicable EC Delegated Regulations. Within this controlled vocabulary, the property <code>dcatap:applicableLegislation</code> is embedded for each value of this vocabulary, referring to one or more applicable EC Delegated Regulations. This allows for an automated tagging of EC Regulations to individual datasets, based on the [<code>mobilitydcatap:mobilityTheme</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-mobility-theme) setting.

# 3. Format information

Author: Peter Lubrich

The formatting of a distribution is expressed in mobilityDCAT-AP via a set of properties. These are:

* [cnt:characterEncoding](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-character-encoding)
* [dct:format](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-format)
* [mobilitydcatap:mobilityDataStandard](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-mobility-data-standard)

There are some usage notes under these four properties explaining the exact meaning.

In addition, any information about the format, which is not captured by the four properties above, can be noted as free text in property [mobilitydcatap:dataFormatNotes](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-dataformatnotes).

Values on [dct:format](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-format) and [mobilitydcatap:mobilityDataStandard](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-mobility-data-standard) are mandatory.
[Controlled Vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used) for these properties are to be used.

The main reason for a disaggregation of the formatting information into several properties is the following:  different aspects of the format, including the encoding, syntax and the information models, usually complement each other, and should be noted separately as metadata. For example, a single distribution might have a specific encoding; and a specific syntax format; and a specific information model. All these aspects should be saved as dedicated metadata. In contrast, it is observed that such different formatting aspects are often mixed up in metadata records, especially on Open Data portals.

# 4. Mobility Data Standard

Author: Peter Lubrich

mobilityDCAT-AP takes account for the many mobility data standards introduced by various international organisations, such as DATEX II, Transmodel, etc. Usually, such standards contain an own information model, and other aspects. A dedicated property [mobilitydcatap:mobilityDataStandard](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-mobility-data-standard) is introduced, which has a dedicated class [mobilitydcatap:MobilityDataStandard](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-mobility-data-standard) as range.

Note that property mobilitydcatap:mobilityDataStandard is a sub-property of [dct:conformsTo](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#conformsTo), and class mobilitydcatap:MobilityDataStandard is a sub-class of [dct:Standard](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#Standard).

Under class mobilitydcatap:MobilityDataStandard, the Mobility Data Standard, as applied to a concrete Distribution, should be referenced.
A corresponding [Controlled Vocabulary](https://w3id.org/mobilitydcat-ap/mobility-data-standard) is provided, listing common mobility data standards. At least one value from this controlled vocabulary is required. If no suitable standard is found in this vocabulary, the "other" entry should be used. 

Optionally, a new individual instance of class mobilitydcatap:MobilityDataStandard can be provided. 
This instance might be used to (a) reference a mobility data standard that is not listed in the controlled vocabulary; 
or (b) provide additional information on an applied mobility data standard (even if listed in the controlled vocabulary), such as version or schema details. 

See the following code example in TTL. There is a reference to a common mobility data standard ("NeTEx", listed in the controlled vocabulary), as well as detailed information about a national profile (an "Italian NeTEx profile") applied for the distribution, via an individual instance of class mobilitydcatap:MobilityDataStandard.
```
   <https://www.example.com/dataset/234r2efhbn/resource/akjsdefh298>
     a dcat:Distribution ;
     [...]
     mobilitydcatap:mobilityDataStandard <https://w3id.org/mobilitydcat-ap/mobility-data-standard/netex> , 
      <https://www.example.com/standard/netex-italian-profile-4.2.0> .

   <https://www.example.com/standard/netex-italian-profile-4.2.0>
     a mobilitydcatap:MobilityDataStandard ;
     dct:title "NeTEx Italian Profile version 4.2.0" ;
     dct:conformsTo <https://w3id.org/mobilitydcat-ap/mobility-data-standard/netex>,
      <https://raw.githubusercontent.com/5Tsrl/netex-italian-profile/refs/heads/main/xsd/NeTEx_publication_Lev5.xsd> ;
     owl:versionInfo "4.2.0" .
```

Please note the XSD schema reference in the example above. This refers to a specific (here: XSD) representation of the described profile.
There are different options how to reference the schema:

* It might be a reference to a platform-hosted catalogue of schemas. In such case, the data platform should keep its own catalogue of commonly used schemas. The data provider should then be able to select an applicable schema from this catalogue when providing the metadata. 
* It might be also a reference to an individual schema that is provided by the data publisher, or a reference to a schema that is hosted externally (like a stakeholder-based DATEX II profile published on the datex2.eu page). In such case, the data provider should be able to upload an own, individual schema, or to link to an external one.

In any case, the schema should be available as a resource.

It is recommended to reuse individual instances of class `mobilitydcatap:MobilityDataStandard` at a NAPs metadata registry, when applicable. Regarding the above example, the IRI of the "Italian NeTEx profile" should be reused whenever this profile is applied, to avoid defining different IRIs for each Distribution referencing this profile.
​

# 5. Geographical coverage​ 

Authors: Petr Bureš, Ed Ooms, Frank Daems, Chrysostomos Mylonas, Diana Tumene, Peter Lubrich

The geographical coverage is used in mobilityDCAT-AP for the describing the geographical reference of a dataset via property [dct:spatial](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-geographical-coverage).

This property uses as range the class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-location).
This class allows for some options when describing the geographical reference . There are some usage notes under [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location) giving some recommendations on such options. These recommendations are concretised next:

The main goal of the geographical reference is to support and enable a geographic search of datasets on a data portal, so an efficient method to tell a geographical reference should be sought.

As the baseline for describing a location, the [Core Location Vocabulary](https://semiceu.github.io/Core-Location-Vocabulary/releases/2.0.2/) by the SEMIC group is referenced. This vocabulary allows three concepts to be used: Location, Geometry, and Address. From these, Location and Geometry can be described as instances of class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-location).

As stated under the usage notes for this class, a geocode (= a named place) is preferred, such as a state, a region, a municipality, etc.

This is done via declaring a one or multiple IRIs from a controlled geocode vocabulary.

Common geocode vocabularies are the EU authority tables, NUTS (Nomenclature des unités territoriales statistiques) or Geonames.org. These are noted as [Controlled Vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-spatial) of mobilityDCAT-AP: 

- EU authority tables for places [places](http://publications.europa.eu/resource/dataset/place), [administrative units](http://publications.europa.eu/resource/dataset/atu), and [countries and territories](http://publications.europa.eu/resource/dataset/country)

- EU NUTS codes [https://publications.europa.eu/resource/authority/nuts](https://publications.europa.eu/resource/authority/nuts).  

- Geonames [https://www.geonames.org/](https://www.geonames.org/) 

These geoplace vocabularies are structured in a hierarchic way, i.e., from higher to lower spatial units.
From such vocabularies, we recommend using always the lowest unit covering the whole area of the described data set.
In addition, a higher hierarchical unit can be found by parsing the selected code or value, and therefore added automatically by the portal system.

In addition to an IRI from a controlled geocode vocabulary, a concrete geometry, bounding box or similar can be named.

There are two options to use class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-location): 

**Option 1: When only naming a geocode (preferred and simplest way):**

Use class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/drafts/latest/index.html#class-location) to DIRECTLY link to geocodes via an IRI.

Code example for Option 1:
```
   example:dataset dcterms:spatial <http://data.europa.eu/nuts/code/CZ010> .
 
```

**Option 2: When naming a geometry, bound box or similar:** 

Create a custom instance of class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/drafts/latest/index.html#class-location), use applicable properties to describe a geometry, bounding box, etc, and (preferably) also link INDIRECTLY to geocodes via the property [dct:identifier](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#location-geographic-identifier). You can also refer to custom geocode vocabs (i.e., outside the [mobilityDCAT-AP Controlled Vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-spatial)) via property [skos:inScheme](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#location-gazetteer).

Code example for Option 2:

```
example:dataset dcterms:spatial example:aCustomInstanceOfLocation .

example:aCustomInstanceOfLocation 
  a dct:Location, skos:Concept ;
  dct:identifier "202" ;
  skos:inScheme [
       a skos:ConceptScheme ;
      dct:issued "2018-11-16T00:01:27+01:00"^^xsd:dateTime ;
      dct:title "UNSD - Methodology - Standard country or area codes for statistical use (M49)"@en 
   ] ;
  skos:prefLabel "Sub-Saharan Africa"@en ;
  dcat:bbox "POLYGON((-62.9951 70.620781,55.813367 70.620781,55.813367 -21.378367,-62.9951 -21.378367,-62.9951 70.620781))"^^gsp:wktLiteral ;
.
```

So, if geocodes are the preferred way to tell a geographical coverage, how should a data portal system handle geocodes?

Data portal systems should allow for selections of geographic names, i.e., by naming a specific name of an area, a city, etc., when adding a metadata record at the system, e.g., for new datasets offered. They should also allow for a geographic name search, i.e., looking up a specific name of an area, a city, etc., across the datasets on a portal. This is done by mapping names to the corresponding codes or values in the geoname vocabulary used. Thus, the NAP should host corresponding mapping tables.

An example:

A data provider wants to publish a dataset for the City of Prague. The data portal system uses NUTS as the geoplace vocabulary.
The data provider will enter the georeference from a predefined list of geonames (e.g., from a drop-down list listing "Praha city" among others); or enter a free-text name ("Praha city"), or use a map to click on the city. In the latter both cases, the system will try to match the entry to the predefined list. In all cases, the portal system will save the georeference via the NUTS code "CZ010" in the internal metadata registry. The code for the corresponding metadata property [dct:spatial](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-geographical-coverage) is shown in the example above (Option 1).

The portal system will also parse the "CZ010" city code to the next higher level, the regional level (Praha region) "CZ01", and the national level for Czech Republic "CZ0".
A data seeker will be able to find the corresponding dataset either by searching "Praha city" or "Praha region" or "Czech Republic" (if free-text search text is provided), or by clicking on corresponding geonames from a drop-down menu, or by clicking on the city on a map (if a map-based search is provided.)
There might be cases, when the data seeker wants to only find datasets which cover the entire region or country. So, he is not interested for datasets which only cover one city, for example. In this case, the above search option for "Czech Republic" would be useless. It is thus recommended to refine the search function in a portal system with options to be selected by the data seeker (e.g., checkboxes like "search only for datasets for entire spatial unit" vs. "search also for datasets partially covering spatial unit"). 

# 6. Rights and Licenses

Author: Peter Lubrich

mobilityDCAT-AP allows for a range of options on how to inform about the terms of use, as applicable for a particular Distribution. This includes applicable rights and licences, and other related information. For example, when creating a new Distribution on a data platform, data providers can provide the following information:
* the type of terms of use (e.g., license, royalty-free, restricted use)
* a reference to a pre-defined standard license (e.g., from the Creative Commons family)
* a reference to a organisation-specific license (e.g., provided on the organisation's website)
* a citation of a customised, distribution-specific set of rules and conditions
* or combinations of thereof

Such information can be expressed via dedicated properties of class [<code>dcat:Distribution</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-distribution).

In particular, these two properties play a role:
* mandatory property [<code>dct:rights</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-rights), with class [<code>dct:RightsStatement</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#rights-statement) as the range
* optional property [<code>dct:license</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-licence), with class [<code>dct:LicenseDocument</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#licence-document) as the range

**The type of terms of use**

At class [<code>dct:RightsStatement</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#rights-statement), there is a mandatory property called [<code>dct:type</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#rights-statement-conditions-for-access-and-usage). This describes the type of terms of use, as a broad categorization. A [Controlled Vocabulary](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-conditions-for-access-and-usage) is provided.

**Reference to a standard license**

You can reference a standard licence via an IRI, being an instance of class [<code>dct:LicenseDocument</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#licence-document). A [Controlled Vocabulary](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-standard-licence) is provided.

**Reference to a organisation-specific license**

Similar to a standard licence, you can reference a organisation-specific licence via an IRI, again being an instance of class [<code>dct:LicenseDocument</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#licence-document). In this case, however, you do not use the controlled vocabulary mentioned above, but provide a company-specific IRI, maybe a website with the organisation's license information.

**Citation of a customised set of rules and conditions**

In this case, you can describe your set of rules and conditions as a free text, and provide it at class [<code>dct:RightsStatement</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#rights-statement) via property [<code>dct:description</code>](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#rights-statement-rights-statement-text).

**Code example**

See the following code example in TTL. The data provider selected the standard license "CC BY 4.0" in this case. He also categorizes the "conditions for access and usage" as "licence provided". And he adds some customised rules ("This data set is only available...").

```
   <https://www.example.com/dataset/234r2efhbn/resource/akjsdefh298>
     a dcat:Distribution ;
     [...]
     dct:license <http://publications.europa.eu/resource/authority/licence/CC_BY_4_0> ;
     dct:rights [ a dct:RightsStatement ;
        dct:type <https://w3id.org/mobilitydcat-ap/conditions-for-access-and-usage/licence-provided> ;
        dct:description "This data set is only available for EEA internal use. A public version of the data set may in the future be available, excluding those data sets for which there is any limitation or restriction in their use (beyond acknowledgement)."@en ] ;
```


Please note that the values from both mentioned Controlled Vocabularies might have a logical relationship. For example, any standard licence listed in the [Controlled Vocabulary "Standard Licences"](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-standard-licence) will imply that the value ["License provided"](https://w3id.org/mobilitydcat-ap/conditions-for-access-and-usage/licence-provided) from the [Controlled Vocabulary "Conditions for access and usage"](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#vocab-conditions-for-access-and-usage) is selected.
However, mobilityDCAT-AP does not set up any rules, constraints etc. for such logical relationships.

# 7. Dataset Series

Author: Peter Lubrich

One of the innovations of [DCAT-AP v3.0.0](https://semiceu.github.io/DCAT-AP/releases/3.0.0/) is the addition of the class Dataset Series. A dataset series is defined as "A collection of datasets that are published separately, but share some characteristics that group them.".
Such concept was discussed in the mobilityDCAT-AP authors group and was found that it might be also beneficial for the mobility domain.

Thus, a class [`dcat:DatasetSeries`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/drafts/latest/index.html#class-dataset-series) was introduced in mobilityDCAT-AP v3.0.0, with the same properties as used in DCAT-AP v3.0.0 for dataset series, but with partially adjusted definitions and usage notes. Also, a property [`dcat:inSeries`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/drafts/latest/index.html#dataset-in-series) was introduced, allowing for a relation from a dataset to a dataset series. 

The mobilityDCAT-AP authors group also provided the following conceptualisation about the usage of dataset series for NAPs and mobility data portals:

<!--* Primary Purpose: A grouping of closely related datasets that share common characteristics but vary along specific dimensions
* Scope: Narrow and focused on variations of the same data
* Relationship Type: Sequential or dimensional variations of essentially the same data
* Management: Typically managed by the same publisher who produces all datasets in the series
* Example: A collection of monthly traffic flow measurements where each dataset covers a different time period

**Practical Distinctions**
1. Relationship Strength: Series items have stronger relationships (often temporal, spatial, or versioning), while catalogue items may be completely unrelated
2. Properties: A series often has specific properties to describe versioning patterns and relationships between members, while catalogues focus on overall inventory management
3. Discovery Purpose: 
* You use a catalogue to find datasets across domains ("show me all transport datasets").
* You use a series to find variations of the same dataset ("show me traffic data for January 2023").
4. Hierarchical Structure: A catalogue often contains dataset series, but a dataset series would not contain catalogues

When we talk about "variations of the same data" in the context of dataset series, we are referring to datasets that share the same fundamental nature but differ in specific, well-defined ways. These variations typically occur along one or more dimensions while maintaining the core identity of the data. Let us explain with some concrete examples:

**Temporal Variations**

This is when you have the same type of data collected over different time periods:

* Monthly traffic counts for the same highway (January 2023, February 2023, March 2023...)
* Annual air quality measurements for the same city (2021, 2022, 2023...)
* Quarterly public transport ridership statistics (Q1 2023, Q2 2023, Q3 2023...)

The data structure, collection methodology, and geographical scope remain consistent, but each dataset represents a different time period.

**Spatial Variations**

This is when you have the same type of data collected for different geographical areas:

* Bus stop locations for different regions (North Region, South Region, East Region...)
* Road network maps for different cities (Berlin, Hamburg, Munich...)
* Bike-sharing station data for different districts within a city

The data structure and attributes are consistent, but each dataset covers a different geographical area.

**Version Variations**

This is when you have the same dataset that has been updated, corrected, or enhanced:

* Traffic sensor data v1.0 (initial release)
* Traffic sensor data v1.1 (with calibration corrections)
* Traffic sensor data v2.0 (with new calculation methodology)

The core data content remains focused on the same subject, but quality improvements or methodological changes create different versions.

**Processing Level Variations**

This is when the same source data is processed at different levels:

* Raw traffic sensor readings (unprocessed)
* Filtered traffic sensor data (removing anomalies)
* Aggregated traffic statistics (daily averages derived from raw data)

The original source data is the same, but the level of processing creates different datasets.

**Modal Variations**

This is when you have the same type of infrastructure or service data for different transport modes:

* Station locations for trains
* Station locations for buses
* Station locations for trams

The data structure and purpose are the same, but each dataset focuses on a different transport mode.-->

**Dataset Series - Why This Concept Matters**

Organising datasets via dataset series is beneficial for datasets that share the same fundamental nature but differ in specific, well-defined ways. These variations typically occur along one or more dimensions while maintaining the core identity of the data.

Understanding that these are variations of the same data rather than independent datasets is crucial because:

1.	They share common metadata elements
2.	They can be processed with the same tools
3.	They can be compared meaningfully
4.	They often supersede or complement each other
5.	Users often need to find specific variations of the same data

Dataset series in (mobility) data provide the structure to organize these variations, making it easier for data consumers to find exactly the variation they need while understanding its relationship to other similar datasets.

There is a defined set of specific dimensions along which datasets typically vary. These dimensions provide the organizing principle for the series and determine how datasets relate to each other.

The main dimensions for dataset variations are:

_Temporal Dimension_

This is when datasets vary by time period. The temporal dimension can be further categorized by:

* Frequency: Daily, weekly, monthly, quarterly, annual
* Coverage: The specific time period each dataset represents
* Reference time: Whether data represents historical records, current conditions, or forecasts

_Spatial Dimension_

This is when datasets vary by geographic coverage. The spatial dimension can be structured as:

* Administrative boundaries: Countries, regions, cities, districts
* Transportation zones: Service areas, fare zones, operational regions
* Network segments: Corridors, routes, line sections
* Hierarchical areas: From national level down to local areas

_Version Dimension_

This represents changes to methodology, corrections, or enhancements:

* Sequential versioning: Numbered updates (v1.0, v1.1, v2.0)
* Release states: Draft, published, deprecated, superseded
* Quality improvements: Corrections, calibration adjustments
* Methodology changes: Algorithm updates, calculation method changes

_Processing Level Dimension_

This represents different levels of processing applied to the same source data:

* Raw data: Original unprocessed measurements or records
* Filtered data: Cleaned data with anomalies removed
* Aggregated data: Statistical summaries derived from raw data
* Enriched data: Raw data with additional derived attributes

_Modal Dimension_

This represents different transport modes for the same type of data:

* Rail: Train, tram, metro
* Road: Bus, car, bicycle
* Maritime: Ferry, shipping
* Air: Flights, airports

_Granularity Dimension_

This represents different levels of detail for the same data:

* Temporal granularity: Minute-by-minute vs. hourly vs. daily
* Spatial granularity: Individual points vs. routes vs. zones
* Entity granularity: Individual vehicles vs. lines vs. fleets

While these are the most common dimensions in mobility data, the specification is flexible enough to accommodate other dimensions that might be relevant for specific use cases. The key is that the dimension must provide a clear, consistent principle for organizing related datasets within a meaningful series.

In practice, many dataset series use hybrid versioning patterns that combine two or more of these dimensions, such as spatio-temporal series (varying by both region and time period) or modal-spatial series (varying by both transport mode and region).

# 8. Organisational and personal information

Author: Daham Mohammed Mustafa, Valentina Carriero, Peter Lubrich

## What is organisational and personal information used for?

The mobilityDCAT-AP data model can declare organisations and/or persons for different use cases:

* Use case 1: name an organisation/a person responsible for the creation and maintenance of the data platform
* Use case 2: name an organisation/a person responsible for the creation and maintenance of a metadata entry
* Use case 3: name an organisation/a person responsible for the provisioning of a dataset
* Use case 4: name an organisation/a person responsible for the provisioning of a dataset series
* Use case 5: name an organisation/a person responsible for the content of the data
* Use case 6: establish a direct contact between the provider of a dataset and the user of a dataset 
* Use case 7: establish a direct contact between the provider of a dataset series and the user of a dataset series

## Which classes and properties are used to declare organisational and personal information?

Organisational and personal information can be provided in mobilityDCAT-AP via the classes [`foaf:Agent`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-agent) and [`vcard:Kind`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-kind).

Both classes define properties describing the name of the relevant organisation/person, the address, and other.

However, depending on the use case, one of the two mentioned classes is used.

For the class [foaf:Agent](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-agent), different **agent roles** are assumed, which can be expressed via different properties.

The original agent role within the DCAT-AP data model used to be to declare a publisher of a dataset via property [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-publisher). This property is also used by mobilityDCAT-AP. 

There might be the need to express other, more specific agent roles. The [DCAT-AP note on Agent Roles](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#agent-roles) also discusses two approaches via additional properties with more specific meanings. 

One approach is to introduce further properties that represent additional types of relationships with an agent. This option is also followed by mobilityDCAT-AP, via introducing the property [dct:rightsHolder](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-rights-holder).

The other approach is to use [W3C’s PROV ontology](https://www.w3.org/TR/prov-o/), which provides a powerful mechanism to express a set of classes, properties, and restrictions that can be used to represent and interchange provenance information. However, this mechanism is not used by mobilityDCAT-AP.

In summary, mobilityDCAT-AP uses two different agent-role properties `dct:publisher` and `dct:rightsHolder` for the above-listed use cases as follows: 

* Use case 1: [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#catalogue-publisher) for class Catalogue
* Use case 2: [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#catalogue-record-publisher) for class Catalogue Record
* Use case 3: [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-publisher) for class Dataset
* Use case 4: [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-series-publisher) for class Dataset Series
* Use case 5: [`dct:rightsHolder`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-rights-holder) for class Dataset 

In contrast, other agent-role properties defined in DCAT-AP such as `dct:creator` are not used.

The following figure shows the potential usages of class [foaf:Agent](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-agent) in a UML diagram.

<img src="https://github.com/mobilityDCAT-AP/mobilityDCAT-AP/blob/gh-pages/drafts/latest/figures/Wiki_UMLdiagram_mobilityDCAT-AP_v3_foafAgent.jpg" width="500">


_Excerpt of mobilityDCAT-AP UML Class Diagram with focus on agent-role properties_


The class [`foaf:Agent`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-agent) is now used to identify an  organisation or a person with the above-mentioned roles. The properties under this class also allow for providing (optional) contact details.
There is one further, optional property [`dct:type`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#agent-type) describing the agent's type via a controlled vocabulary. This property can be used to determine, among others, the hierarchy of a public authority (local, regional, national, supranational). Such organisation types are often data providers at mobility data portals, so much information is seen beneficial.

For the above-listed use cases 6 and 7, the [`vcard:Kind`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-kind) is applied. This class is only used via the property [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-contact-point). This class does not imply an agent role as the value of this property is contact data, rather than a representation of the organisation as such. See the[DCAT-AP note on Agent Roles](https://semiceu.github.io/DCAT-AP/releases/3.0.1/#agent-roles) on that differentiation.

In summary, mobilityDCAT-AP uses the property `dcat:contactPoint` for the above-listed use cases as follows: 

* Use case 6: [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-contact-point) for class Dataset
* Use case 7: [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-series-contact-point) for class Dataset Series

Similar to the Agent class, a couple of properties for class [`vcard:Kind`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#class-kind) are defined, specifying contact information. Of these properties, [`vcard:fn`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#kind-name) and [`vcard:hasEmail`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#kind-email) are mandatory. 

## How to handle overlapping information for properties `dct:publisher` and `dcat:contactPoint`?

With the above concepts, there might be overlaps of the organisational and personal information for a dataset or a dataset series, when using both properties [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-publisher) and [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-contact-point). 

Practical advice how to populate both properties is given next:

In most portal systems, the contact information can be populated from the data portal's user registry (i.e., users are required to sign in before they use the data portal) and/or from dataset-specific contact information. 

In such systems, information for [`dct:publisher`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-publisher) should be automatically populated from the user's registry.

The same information (from the user's registry) can also be copied into [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-contact-point), as it is assumed the the data provider and the contact point are identical. Optionally, the system could provide a GUI field "contact information" (name and email) when entering dataset-specific metadata, which can be freely entered by the metadata publisher. This GUI entry might then override the information for [`dcat:contactPoint`](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-contact-point).

## How does an example code look like?

See the following code example in TTL. There is an organisation named as the publisher for the dataset. The same organisation acts as the contact point for the dataset.

```
example:dataset dcterms:publisher example:aCustomPublisher .

example:dataset dcat:contactPoint [
    a vcard:Kind, vcard:Organization ;
    vcard:hasEmail <mailto:info@greatpublisher.com>> ;
    vcard:fn "Great Publisher"
  ];
 
example:aCustomPublisher
  a foaf:Organization ;
  foaf:workplaceHomepage <https://www.greatpublisher.com/> ;
  foaf:name "Great Publisher" ;
  foaf:mbox <mailto:info@greatpublisher.com> 

.
```

## How to deal with personal information included in metadata?

When implementing mobilityDCAT-AP, data providers should be mindful of personal information included in metadata. While contact information is essential for data discoverability and usability, care must be taken to avoid unnecessary exposure of personally identifiable information (PII).

Data publishers SHOULD prioritize organizational information over personal details.
- *Organizational information* (general email addresses, organization names, general phone numbers) SHOULD be used whenever possible for contact points, publisher information, and agent details.
- *Personal information* (individual names, personal email addresses, direct phone numbers) SHOULD NOT be exposed in publicly accessible metadata unless absolutely necessary. The exposure of personal information, such as a personal name and email address, may be restricted to the public. Instead, there might be an anonymous contact channel, e.g. a contact button on the GUI that triggers an email to the agent.

Implementers should be aware of applicable privacy regulations such as the General Data Protection Regulation (GDPR) in Europe, which place specific requirements on the processing of personal data.

