After processing the [[BAG]] data to [FSS](https://github.com/ObjectVision/GeoDMS/wiki/FSS) format with the [[BAG20 Xml2FSS]], you can start making snapshots. The BAG20 Xml2FSS is part of the [[BAG Toolkit|Home]]

A snapshot is defined as a **state of the BAG at a specific date**, in which the identifiers of each BAG object can be used as primary keys.

Snapshots can also made for: 
- the whole of the Netherlands, or a specific geographic extent
- all or a selection of states per BAG object type.
- with or without 'stange values' (probably data errors)

Snapshots can be made in the following formats:
- [FSS](https://github.com/ObjectVision/GeoDMS/wiki/FSS) advised if the resulting data is used in other GeoDMS projects
- [GeoPackage](https://github.com/ObjectVision/GeoDMS/wiki/Geopackage) advised if the resulting data is used to work with also in other tools like QGIS. [[GeoParaat]] is an example of snapshots made available in GeoPackage format.  

## selection

To select the state of the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") at a
specfic date, we use the following three selection criteria:

-   The snapshot date must be **the same or later than the BEGINDATUM**
    field of each BAG object
-   The snapshot date must be **before the EINDDATUM** of each BAG
    object field or the EINDDATUM field is empty.

Due to errors in the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") the
identifiers in the resulting entities of this selection process are
still not always unique. Therefore we use a [unique](unique "wikilink")
operation (group by) on these identifiers to force this condition.

## derived entities and attributes

In a full snapshot the following additional information is calculated
and added to the snapshot result:

1.  **woonpand_type**: This uint8 [attribute](attribute "wikilink") is
    added for each pand in the
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").
    Based on the geometry of neighboring panden and the number of
    related residential verblijfsobjecten, a type is derived.
2.  **adres**: a new table, based on the nummeraanduidingen with all
    address fields and a point geometry for each address. These
    geometries are mainly derived from the verblijfsobject point
    geometries, for ligplaatsen/standplaatsen and verblijfsobjecten with
    polygon geometries, the centroid is used.

Optional, if the height information [parameter](parameter "wikilink")
is set to True (see [How to use the
script](How_to_use_the_BAG_Snapshot_script "wikilink")), two additional
[attributes](attribute "wikilink") are added for each pand in the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink"):

1.  AHN_hoogte: an uint16 [attribute](attribute "wikilink") with the
    height of the pand in cm, based on the 70th percentile of all AHN 3
    observations in the pand polygon.
2.  AHN_inwinjaar: an uint16 [attribute](attribute "wikilink") with the
    year the used AHN 3 observations for the pand were collected. For
    panden with a bouwjaar later than the the inwinjaar, we advice not
    to use the AHN_hoogte.

## how to use the script

-   [How to use the
    script](How_to_use_the_BAG_Snapshot_script "wikilink")

## requirements/licensing/download

-   See [BAG Toolkit 2.2](BAG_Toolkit_2.2 "wikilink")

## troubleshooting

If updating item: MaakVolledigeSnapshot or MaakAdressenTabe results in
an error, check if:

1.  your %SourceDataDir%/BAG20/date/FSS folder contains FSS folders for
    each BAG object type (don't forget step 6 of the
    [Xml2FSS](Xml2FSS "wikilink") process).
2.  your %SourceDataDir%/PHN folder contains a PHN_20210101.fss folder
    with 7 files, see also [requirements](BAG_Toolkit_1.1 "wikilink").

After solving, ignore the error(s) and reload the configuration file.

## result

Based on the chosen item, you will get a full snapshot of all
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
types with additional [attributes](attribute "wikilink")/entities or
only an address table for a specific date and optionally extent and
states.

Both date and extent become subfoldernames of the resulting FSS files.
The address table can be used for geocoding, The full snapshot can also
be used for many applications that need a snapshot of the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").

In the resulting snapshot folder als meta information is stored in a
file called: *overzicht.txt*.

This file describes the number of objects selected for each
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") object
type and some possible errors/strange values.