# BAG Toolkit

## introduction

[alt=WZWKaartKennemerland\|thumb\|WZWKaartKennemerland](File:WZWKaartKennemerland.png "wikilink")

The [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") Toolkit is used to model with the [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink"). The BAG Toolkit 2.2 version is developed to process the BAG 2.0 (for the [BAG](BAG "wikilink") 1 you can still use the [BAG Toolkit 1.1](BAG_Toolkit_1.1 "wikilink")).

The [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") is a
rich dataset which can be used in many applications, but its exchange
format (xml) is not very convenient for calculations and selections.

With the [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
Toolkit you can make the data available in a suitable format for
modelling, calculate snapshots, derive entities/attributes and use the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") addresses
for geocoding.

extra attributes are:

-   WoningType, see for example [Woningtype layer in a
    ResidentialServices
    webmap](https://kl.wzwkaart.nl/app/map/1?zoom=10&center=104873,488856&layerIds=11003,31000,21002)
-   Altitude

The snapshot process also generates an address table, with
[RD-coordinates](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten).

## components

The BAG Toolkit consists of three tools:

1.  [BAG20_Xml2FSS](BAG20_Xml2FSS "wikilink") -> To make the
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
    available in a format suitable for modelling.
2.  [BAG20_MakeSnapshot](BAG20_MakeSnapshot "wikilink") -> To make a
    snapshot of the
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") at a
    specific date and optional for a geographic extent/state selection
    and calculate (optional) derived entities and attributes.
3.  [GeoCode](GeoCode "wikilink") -> To geocode addresses with meta
    information on how the results are derived. This tool we developed
    with the [Spinlab department of the VU](https://spinlab.vu.nl/).

## requirements

-   [GeoDMS](GeoDMS "wikilink") version
    [7.326](GeoDms_Setups "wikilink") or later
-   Internal ram: 16 GB or more (as the
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") is a
    very large dataset)
-   Hard disk space: 40 GB or more
-   Access rights to your LocalDataDir (C:\\LocalData) and SourceDataDir
    (default C:\\SourceData). If not adjust these
    [placeholders](Folders_and_Placeholders "wikilink") with the
    [GeoDMS GUI](GeoDMS_GUI "wikilink") > Tools > Options.
-   For height information in snapshot, download the
    [PHN](https://www.geodms.nl/downloads/PHN/PHN_20210101.fss.zip) and
    unzip it in your %SourceDataDir%/PHN folder, see also [Folders and
    Placeholders](Folders_and_Placeholders "wikilink")

## license

The BAG Toolkit is available under [GNU-GPL version 3
license](http://www.gnu.org/licenses/gpl-3.0.html)

## download

The [BAG](BAG "wikilink") Toolkit scrips can be downloaded
[here](https://www.geodms.nl/downloads/BAG/bag_toolkit_v22_20220104.zip).
Extract the files from the .zip file in your self made [project
folder](Folders_and_Placeholders "wikilink") (e.g D:\\prj\\BAG_toolkit)

## see also

-   Since 2020, the scripts and resulting
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
    snapshots in [geopackage format](wikipedia:GeoPackage "wikilink")
    are also available via [geoparaat](http://geoparaat.nl)
-   This [configuration example (with
    data)](BAG_relate_attributes_and_make_grids_example "wikilink")
    show how a BAG snapshot can be used to relate attributes (e.g. to
    calculate the vbo surface or the address range for each pand) or how
    to make grid maps with the [BAG](BAG "wikilink").
