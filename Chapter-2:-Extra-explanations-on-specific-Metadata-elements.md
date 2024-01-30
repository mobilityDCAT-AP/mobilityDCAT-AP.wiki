# 2.1 Mobility Data Theme (Peter Lubrich)

Discussion about legacy / national vocabularies (emails with Jonas)


# 2.2 Formatting of a dataset​ (Peter Lubrich)

The formatting of a single distribution is done via the following four layers:

* [cnt:characterEncoding](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-character-encoding)
* [dct:format](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-format)
* [mobilitydcatap:grammar](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-grammar)
* [mobilitydcatap:mobilityDataStandard](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#distribution-mobility-data-standard)

Values on dct:format and mobilitydcatap:mobilityDataStandard are mandatory, the others are optional.
Controlled vocabularies for these layers are to be used.
​

# 2.3 Geographical coverage​ 

Authors: Petr Bureš, Ed Ooms, Frank Daems, Chrysostomos Mylonas, Diana Tumene

The Geographical Coverage is used in mobilityDCAT-AP for the describing the spatial reference of a dataset via property [dct:spatial](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-spatial-coverage).


This property is expressed via the Class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location).
This class allows for some options when describing the georeference. There are some usage notes under [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location) giving some recommendations on such options. These recommendations are concretised next:

The main goal of the georeference is to support and enable a geographic search of datasets on a NAP portal, so an efficient georeferencing should be sought.

First, the [ Core Location Vocabulary](https://semiceu.github.io/Core-Location-Vocabulary/releases/2.0.2/) by the SEMIC group should be used. This vocabulary allows three concepts to be used: Location, Geometry, and Address. From these, Location and Geometry are used to specify instances of Class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location).

As stated under the Usage Notes for this Class, a named place is preferred, such as a state, a region, a municipality etc.

This done via declaring a predefined geoplace vocabulary under property [skos:inScheme](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#location-gazetteer), and one or several codes or values from this vocabulary under property [dct:identifier](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#location-geographic-identifier).

Common geoplace vocabularies are the EU authority tables, NUTS (Nomenclature des unités territoriales statistiques) or Geonames. These are noted as [Controlled Vocabularies](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#controlled-vocabularies-to-be-used) of mobilityDCAT-AP.

Thes geoplace vocabularies are structured in a hierarchic way, i.e., from higher to lower spatial units.
From such vocabularies, we recommend using always the lowest unit covering the whole area of the described data set.
In addition, a higher hierarchical unit can be found by parsing the NUTS code and therefore added automatically by the NAP system.

For example NUTS: http://data.europa.eu/nuts/code/CZ020 

Geonames: http://sws.geonames.org/3339576 (https://www.geonames.org/)  

An example:
A data provider 
      <dct:spatial> 
        <dct:Location>
           <skos:inScheme rdf:resource="http://publications.europa.eu/resource/authority/notation-type/NUTS         
           <dct:identifier rdf:resource="http://publications.europa.eu/resource/authority/country/SWE"/><!-- ADDED; recommended property for class Location-->
        </dct:Location>
      </dct:spatial>
In NAP systems should be able to allow for a name search, i.e., looking up a specific name of an area, a city etc. across the datasets on a NAP. This is done via a mapping names with the corresponding codes or values of the used geoname vocabularies. of us = how? 

 


