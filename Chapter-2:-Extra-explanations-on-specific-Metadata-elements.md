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

The Geographical Coverage is used in mobilityDCAT-AP for the describing the spatial reference of a data catalogue (via property [dct:spatial](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#catalogue-spatial-coverage) or a dataset (via property [dct:spatial](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#dataset-spatial-coverage).

In both cases, the Class [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location) is used, which provides some options for describing the georeference.

There are some usage notes under [dct:Location](https://mobilitydcat-ap.github.io/mobilityDCAT-AP/releases/index.html#properties-for-location) giving some recommendations on such options. These recommendations are concretised next:


<!---

First brainstorming done in Thessaloniki meeting, see notes at [Sharepoint](https://rupprechtconsultde.sharepoint.com/:w:/r/sites/NAPCOREallpartners/Shared%20Documents/SubWG4.4/Work%20Items/Work%20Item%204.4.3.3%20Support%20%26%20dissemination%20to%20NAP%20operators/Accompanying%20Guideline/Notes%20from%20Writing%20Session%20on%20June%2016th,%202023/Accompanying%20document%20notes%20from%20the%20discussion%20group%20on%20geographical%20coverage.docx?d=w9261b97ad84347ccaf20f5aad47686ad&csf=1&web=1&e=wjAb6Q)

Goal of this sub-chapter: Explain how a georeference for one dataset (property "dct:spatial" under class Dataset) can/should be described​!

There are several options: by spatial regions (=geographic coordinates) and/or named place (=Controlled vocabulary)​

Some text already formulated on DCAT-AP website:​

https://joinup.ec.europa.eu/release/how-should-dctspatial-and-dctlocation-be-used​

Potential questions in this context: (Petr)

What of the georeference options are recommended, and how are they realised? -> make a recommendation!

How does the "dct:spatial" property support/enable geographic search of datasets on a NAP portal? -> discuss!

-->