# BAG Toolkit

[[images/300px-WZWKaartKennemerland.png]]

The [[BAG]] Toolkit is used to model with the BAG. The current version of the toolkit works with the BAG 2.0 format.

The BAG is a rich dataset which can be used in many applications, but its exchange format ([xml](https://nl.wikipedia.org/wiki/Extensible_Markup_Language)/[gml](https://nl.wikipedia.org/wiki/Geography_Markup_Language)) is not very convenient for calculations and selections.

With the BAG Toolkit you can make the data available in a suitable format for modelling, calculate snapshots, derive entities/attributes and use the BAG addresses for [geocoding](https://en.wikipedia.org/wiki/Address_geocoding).

The following extra attributes are or can be calculated:
- [[residential type (woningtype)|Woonpand typering]], see for example [residential type layer in a residential services webmap application](https://kl.wzwkaart.nl/app/map/1?zoom=10&center=104873,488856&layerIds=11003,31000,21002)
- altitude

The snapshot also gives every address (nummeraanduiding) a point geometry in [RD-coordinates](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten), with its street and place name.

## components

The BAG Toolkit consists of three tools:

1. [[BAG20 Xml2MMD]] -> To make the BAG available in a format suitable for modelling: one [MMD](https://github.com/ObjectVision/GeoDMS/wiki/MMD) store per BAG object type, with the full history. Until 2026 this tool was called BAG20 Xml2FSS, after the storage format it wrote then.
2. [[BAG20 MakeSnapshot]] -> To make a snapshot of the BAG at a specific date: one store, _bag.mmd_, with all object types, the relations between them, the derived attributes and the classifications, or a GeoPackage.
3. [[GeoCode]] -> To geocode addresses with meta information on how the results are derived. This tool we developed with the [Spinlab department of the VU](https://spinlab.vu.nl/).

The tools form a pipeline: the BAG 2.0 XML extract goes into Xml2MMD, its stores go into MakeSnapshot, and the snapshot goes into your own project. GeoCode reads the Xml2MMD stores directly, as it selects its own reference date.

### additional
- The toolkit also contains a script called _BAG20_ReadAndProcessSnaphot.dms_, as an example on how to read a snapshot and process it for different applications: it opens _bag.mmd_ and relates verblijfsobjecten to panden and addresses, and it is documented [here](https://github.com/ObjectVision/GeoDMS/wiki/BAG-relate-attributes-and-make-grids-example).
- In the _/bat_ subfolder, _RunXml2MMD.bat_ runs the conversion from the command line in one GeoDmsRun process under a memory budget, see [[BAG20 Xml2MMD]]. _RunMultipleMakeSnapshots.bat_ is an older example of making a series of snapshots for different dates with the environment variable _snapshot_date_env_; adapt its GeoDMS path and item names before use.

## requirements

- [GeoDMS 20.20.0](https://github.com/ObjectVision/GeoDMS/releases) or later. Xml2MMD refuses an older GeoDMS through an IntegrityCheck on its root, and the snapshot stores can only be read back from 20.20.0 on, as the MMD dictionary records the tiling of the large tables since that version. The visualisation styles and labels of the ligplaats and standplaats tables are written into the snapshot by 20.21.0 or later.
- Internal ram: 16 GB or more (as the BAG is a large dataset). With 16 GB the conversion and the snapshot each take roughly half an hour to an hour; with more memory the memory budget of _RunXml2MMD.bat_ lets the conversion process file sets side by side.
- Hard disk space: 40 GB or more
- Access rights to your LocalDataDir (default: C:\LocalData) and SourceDataDir (default: C:\SourceData). If not adjust these [placeholders](https://github.com/ObjectVision/GeoDMS/wiki/Folders-and-Placeholders) with the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS-GUI): menu option > Tools > Options > Advanced tab.
- For height information in a snapshot, download the [**PHN**](https://www.geodms.nl/downloads/PHN/PHN_20230101.fss.zip) and unzip it in your _%SourceDataDir%_/PHN folder. PHN stands for: Pand Hoogte Nederland, based on the [AHN4](https://www.ahn.nl/ahn-4).

## license

The BAG Toolkit is available under [GNU-GPL version 3 license](http://www.gnu.org/licenses/gpl-3.0.html).

## download

The BAG Toolkit scripts can be downloaded [here](https://github.com/ObjectVision/BAG-Tools). Activate the green Code tool, use the url to make a GIT clone or just download the code as zip file and unzip this file in a project folder like: _D:\prj\BAGTools_.

## see also

- Since 2020, BAG snapshots in [Geopackage format](https://github.com/ObjectVision/GeoDMS/wiki/Geopackage) are also available via [Geoparaat](http://geoparaat.nl).
- This [configuration example (with data)](https://github.com/ObjectVision/GeoDMS/wiki/BAG-relate-attributes-and-make-grids-example) shows how a BAG snapshot can be used to relate attributes (e.g. to calculate the vbo surface or the address range for each pand) or how to make grid maps with the BAG.
