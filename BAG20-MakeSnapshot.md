After processing the [[BAG (Dutch)|BAG]] data to [MMD](https://github.com/ObjectVision/GeoDMS/wiki/MMD) stores with [[BAG20 Xml2MMD]], you can start making snapshots.

The BAG20 MakeSnapshot is part of the [[BAG Toolkit|Home]]

A snapshot is defined as a **state of the BAG at a specific date**, in which the identifiers of each BAG object can be used as primary keys.

Snapshots can also be made for:
- the whole of the Netherlands, or a specific geographic extent
- all or a selection of states per BAG object type.
- with or without 'strange values' (probably data errors)

Snapshots can be made in the following formats:
- [MMD](https://github.com/ObjectVision/GeoDMS/wiki/MMD): one store, _bag.mmd_, with all object types, the relations between them and the classifications. Advised if the resulting data is used in other GeoDMS projects.
- [GeoPackage](https://github.com/ObjectVision/GeoDMS/wiki/Geopackage): advised if the resulting data is used to work with also in other tools like QGIS. [[GeoParaat]] is an example of snapshots made available in GeoPackage format.

## date selection

To select the snapshot of the BAG for a specific date, we use the following selection criteria:
- The snapshot date must be **the same or later than the BEGINDATUM** field of each BAG object
- The snapshot date must be **before the EINDDATUM** of each BAG object field or the EINDDATUM field is empty.

Due to errors in the BAG the identifiers in the resulting entities of this selection process are still not always unique. Therefore we use a [unique](https://github.com/ObjectVision/GeoDMS/wiki/Unique) function (group by) on these identifiers to force this condition.

## the snapshot store

In MMD format the whole snapshot is one store, _bag.mmd_, with a table per object type next to the address information and the classifications. Because everything is in one store, the references between the object types are stored as real relations, not as identifier strings:

<pre>
bag.mmd
    woonplaats            geometry, identificatie, woonplaatsNaam, meta
    openbareruimte        identificatie, naam, type, woonplaats_rel, meta
    nummeraanduiding      identificatie, huisnummer, huisletter, toevoeging, postcode, typeAdresseerbaarObject,
                          openbareruimte_rel, woonplaats_rel, geometry, X, Y, straatnaam, woonplaatsnaam, meta
    ligplaats             geometry, identificatie, Label, nummeraanduiding_rel, meta, nevenadres, BrushColor, PenColor
    standplaats           geometry, identificatie, Label, nummeraanduiding_rel, meta, nevenadres, BrushColor, PenColor
    pand                  geometry, identificatie, bouwjaar, woonpand_type_rel, meta, gebruiksdoelen
    vbo                   geometry, identificatie, oppervlakte, nummeraanduiding_rel, pand_rel, meta,
                          gebruiksdoelen, gerelateerdPand, nevenadres
    status_ligplaats, status_pand, status_vbo, status_nummeraanduiding,
    status_openbareruimte, status_woonplaats
                          Label, selected            (standplaats shares the code list of ligplaats)
    type_woonpand         Label, name, BrushColor, PenColor
</pre>

Every identifier that can be found back with a relation has been left out: a verblijfsobject carries _pand_rel_ and _nummeraanduiding_rel_ rather than the pand and nummeraanduiding identifiers, and the pand identifier is `pand/identificatie[vbo/pand_rel]`.

_vbo/pand_rel_ is the pand that the verblijfsobject refers to in the BAG; when it refers to more than one, the last of them, and the table _vbo/gerelateerdPand_ holds all of them. The woonpand type counts the verblijfsobjecten of a pand through this relation. Until October 2026 _pand_rel_ was the pand in which the point of the verblijfsobject lies. A snapshot with all statuses has many points that lie in more than one pand, such as a demolished or never realised pand and its successor, and which of those was taken depended on the GeoDMS version. On the extract of 2026-08-08, 69,242 verblijfsobjecten got another pand between GeoDMS 20.20.0 and 20.24.0, and 60,082 panden another woonpand type; with the relation as it is now, both versions give the same.

So a snapshot made with this version differs from an older one: on that extract, 384,105 verblijfsobjecten (3.6%) get another pand than the one that contains their point, and 288,909 panden another woonpand type. Most of them, 347,944, refer to one pand only and lie in it, but their point also lies in another pand that was taken before.

The _meta_ container of each object type holds the generic BAG attributes: BEGINDATUM, EINDDATUM, VOORKOMENIDENTIFICATIE, TIJDSTIPREGISTRATIE, EINDREGISTRATIE, DOCUMENTDATUM, DOCUMENTNUMMER, IS_GECONSTATEERD, and the status as a code, _status_rel_, into the status table of that object type, which carries the label and whether the status is part of the default selection.

The _ligplaats_ and _standplaats_ tables carry a visualisation style of their own, a constant _BrushColor_ and _PenColor_: water blues for the ligplaatsen, which lie in the water, and sand and brown for the standplaatsen, which lie on land; both tables open as a map from the tree view, and both have a _Label_, the identificatie, which the map view shows as the label of a feature and a table view as its name. So in a map view with both layers the legend tells which colour belongs to which (issue #5). The style is written into the store by GeoDMS 20.21.0 or later; an older version writes the two parameters without their meaning, and a snapshot written before this change has none.

The store is self describing: its _0Dictionary.dms_ declares all tables and attributes, so a reader opens it with an empty holder. Three units are referred to by absolute path and have to exist in the reading project under exactly these names: _/geometries/rdc_ (dpoint, RD in metres), _/eenheden/jaar_ (int16) and _/eenheden/datum_ (int32).

<pre>
container geometries { unit&lt;dpoint&gt; rdc : SpatialReference = "EPSG:28992"; }
container eenheden   { unit&lt;int16&gt; jaar; unit&lt;int32&gt; datum; }

container bag : StorageName = "%SourceDataDir%/BAG/snapshots.ext/20260101/bag.mmd", StorageReadOnly = "True"
{
}

attribute&lt;string&gt; pand_id (bag/vbo) := bag/pand/identificatie[bag/vbo/pand_rel];
</pre>

The script _BAG20_ReadAndProcessSnaphot.dms_ in the toolkit does exactly this and goes on to relate verblijfsobjecten, panden and addresses. Reading the large tables of the store requires GeoDMS 20.20.0 or later, as the dictionary records their tiling since that version.

## derived entities and attributes

In a full snapshot the following additional information is calculated and added to the snapshot result:

1. **[[woonpand_type|Woonpand typering]]**: for each pand a type is derived, based on the geometry of neighbouring _panden_ and the number of related residential verblijfsobjecten. It is stored as _pand/woonpand_type_rel_ into the _type_woonpand_ table, which carries the labels and the colours for a map.
2. **addresses**: each nummeraanduiding gets a point geometry, with _X_ and _Y_, and the _straatnaam_ and _woonplaatsnaam_ it refers to. The geometries are mainly derived from the verblijfsobject point geometries; for ligplaatsen/standplaatsen and verblijfsobjecten with polygon geometries, the centroid is used. Earlier versions wrote these as a separate _adres_ table; as that table had the same rows as the nummeraanduiding, it has been merged into it.

Optional, if the height information parameter is set to True (see [[How to use the MakeSnapshot Script]]), a second store _pandhoogte.mmd_ is written next to _bag.mmd_, row by row aligned with its _pand_ table, with two attributes:

1. AHN_hoogte: an uint16 attribute with the height of the pand in cm, based on the 70th percentile of all AHN observations in the pand polygon.
2. AHN_inwinjaar: an uint16 attribute with the year the used AHN observations for the pand were collected. For panden with a bouwjaar later than the inwinjaar, we advise not to use the AHN_hoogte.

## how to use the script

- [[How to use the MakeSnapshot Script]]

## requirements/licensing/download

- See [[BAG Toolkit|Home]]

## troubleshooting

If updating item: MaakVolledigeSnapshot or MaakAlleenAdressenTabel results in an error, check if:

1. your _%SourceDataDir%_/BAG/_date_/mmd folder contains the stores of all BAG object types as written by [[BAG20 Xml2MMD]]. The script checks for _pand/nr_stores.csv_ in that folder and reports _bevat geen volledige set van MMD stores_ if it is missing.
2. your _%SourceDataDir%_/PHN folder contains a PHN_<I>date</I>.fss folder with 7 files, see also [requirements](https://github.com/ObjectVision/BAG-Tools/wiki#requirements), if you asked for height information.

After solving, ignore the error(s) and reload the configuration file.

## result

Based on the chosen item, you will get a full snapshot of all BAG object types with additional attributes/entities for a specific date and optionally extent and states.

Both date and extent become subfolder names of the resulting snapshot folder: _%SourceDataDir%_/BAG/snapshots.ext/_optional_geo_selection_name_/_date_.new, containing _bag.mmd_, optionally _pandhoogte.mmd_, or the GeoPackage. The address information in the store can be used for geocoding, for instance with [[this script|GeoCode]].

The full snapshot can also be used for many applications that need a snapshot of the BAG.

In the resulting snapshot folder also meta information is stored in a file called: *overzicht.txt*.
This file describes the number of objects selected for each BAG object type and some possible errors/strange values.
