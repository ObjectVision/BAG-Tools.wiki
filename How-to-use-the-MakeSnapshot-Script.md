This page describes how to use the BAG20_MakeSnaphot.dms script to make a [[BAG20 MakeSnapshot]].

## date configuration

Make sure your _%SourceDataDir%_/BAG/_date_/mmd folder contains the MMD stores for each BAG object type, resulting from [[BAG20 Xml2MMD]].

Then configure the code lines (in the top of the BAG20_MakeSnaphot.dms scriptfile):

<pre>// te configureren
parameter&lt;string&gt; BAG_Date            := '<I>20260108</I>';
parameter&lt;string&gt; Snapshot_Date_Input := '<I>20260101</I>';
//</pre>

Adapt the **BAG_Date** to the date for the downloaded BAG source, also configured as date in the [[BAG20 Xml2MMD]] script.
The source MMD stores for making the snapshot will now be read from the StoreDir, configured as:  <BR><I>'%SourceDataDir%/BAG/' + BAG_Date + '/mmd'</I>;<BR> If the results of [[BAG20 Xml2MMD]] are saved in another folder, adjust also the StoreDir.

The **Snapshot_Date_Input** defines for which date the snapshot is made. Always choose a date before the BAG_Date. In a batch run the environment variable _snapshot_date_env_ overrides it, which is how _bat/RunMultipleMakeSnapshots.bat_ makes a series of snapshots.

For both parameters use the _yyyymmdd_ format. In this example the BAG data was downloaded on the 8th of January 2026, from which a snapshot is made for the 1st of January 2026.

After opening the BAG20_MakeSnaphot.dms script in the GeoDMS GUI, the _snapshots_ folder contains a set of examples for generating a snapshot, with different options. A template _MakeSnapshot_ is configured for each example with as first parameter always the date for which the snapshot is made.

The other parameters define the snapshot options, described in the next paragraphs.

## polygon engine (GEO_ENGINE)

The [[woonpand typering|Woonpand typering]] (vrijstaand, twee onder 1 kap, hoekwoning, tussenwoning) counts the neighbours of a pand by inflating the pand geometries a little and pairing the ones that then overlap. Which family of polygon operators does that is set by **GEO_ENGINE**, a `ConfigSettings/Overridable` setting of the configuration:

- `geos` (default): `geos_buffer_multi_polygon` and `geos_polygon_connectivity`;
- `dms` (GeoDMS 20.20.0 or later): `dms_minkowski_sum` with an octagonal kernel and `dms_polygon_connectivity`, GeoDMS's own sweep, which accepts polygons that are not valid.

Every pand is inflated by 0.2 m, so two panden up to 0.4 m apart count as neighbours. With `geos` that is a round buffer. With `dms` the octagon is drawn around that circle, so `dms` finds every neighbour that `geos` finds, plus about 0.2% more that lie 0.40 to 0.43 m apart in a diagonal direction. That can give a few panden another woonpand type. On the first 100,000 panden of a snapshot of 2026, the neighbour step took 0.2 s with `dms` and 1.3 s with `geos`.

It is given on the command line through the environment variable `GEODMS_Overridable_GEO_ENGINE=dms`, or in the GeoDMS GUI under Tools > Options. The default is `geos`. The simplification of the pand geometries stays a geos operation under both settings, since the dms family has no simplify.

## snapshot options configuration

The following options need to be configured for a snapshot.

### geographic selection (second parameter)

If the second parameter is configured to _False_, the snapshot is generated for the whole of the Netherlands.

To configure a geographic selection, set this second parameter to _True_.

<details><summary> A geographic selection can be configured in two ways:</summary>

1. Define a rectangle (all vbo's and related objects within the rectangle will be selected): <BR>
This is the way that is active by default. Set the _X_min_, _X_max_, _Y_min_ and _Y_max_ parameters for the requested extent in the container: geo_selectie/pointset. These parameters describe the selection rectangle to be used.

2. Use an ESRI polygon shapefile: <BR>The code for this is in the script, but in comments. Comment the code block of the rectangle, from _nrofrows = 1_ up to and including the closing brace of the _pointset_, and uncomment the block starting with <I>: StorageName     = "%ProjDir%/data/geo_sel.shp"</I>. Then replace the file _./data/geo_sel.shp_ in your project folder with the ESRI polygon shapefile you want to use for the selection. If you want to keep this file at another location, you can also adjust the StorageName configured for the _geo_selectie_ item to refer to this location.

In both cases we advise to configure the _Label_ parameter to a clear name of your selected area. This label will become a subfolder in the resulting snapshot folder.
</details>

### status selection (third parameter)

The BAG contains (meta) information on the states of objects. Selections can be made on the states, for instance to exclude buildings still under construction.

If the third parameter is configured as _False_, the snapshot is generated for all states of all objects. To configure a snapshot with state selections, set this third parameter to _True_.

The state selections can be viewed and adapted in the file _cfg/BAG20_MakeSnaphot/status.dms_: for each object type the unit **typeringen/status/_objecttype_** lists its states with a _selected_ flag, e.g. _typeringen/status/pand_ for the states of panden. The same code lists end up in the snapshot store, as the _status_*_ tables, so a reader of the snapshot can see which states were selected.

The default selection states are derived from the Vesta project (October 2018) and, for panden, from the CBS definition of the housing stock (afleiden woonvoorraad, 2023).

### filter strange values, expected data errors (fourth parameter)

Although the quality of the BAG increases, still data errors do occur. In the snapshot you can choose to filter out 'strange values', probable data errors. This is advised in most cases, unless you want to use the snapshot for solving data errors in the BAG.

Configure this parameter to _True_ to filter the probable data errors and _False_ to keep the probable errors in the snapshot.

<details><summary>The current version of the filtering, filters on three aspects:</summary>

1. The area of panden should be smaller than 100.000.000 square metres, such large panden are unlikely and cause problems in deriving the woonpand_type attribute.
2. The length and width of the panden should be smaller than 5000 metres, such panden are also unlikely.
3. The centroid of the panden should be located in the Netherlands.

Other filters can be added. </details>

### height information (fifth parameter)

Information on the height of panden can be added to the snapshot. Configure the fifth argument to _True_ if height information is desired and to _False_ if not so.

The height information is derived from the PHN (Pand Hoogtes Nederland) database, which is derived from the AHN. It is written as a separate store, _pandhoogte.mmd_, next to _bag.mmd_, aligned row by row with the _pand_ table.

See [requirements for PHN](https://github.com/ObjectVision/BAG-Tools/wiki#requirements) before making a snapshot with height information.

### format (sixth parameter)

The sixth parameter indicates the format of the resulting snapshot. The current version of this script supports two options:
1. MMD: generates the whole snapshot as one store, _bag.mmd_. This is advised if the resulting data is used in other GeoDMS projects.
2. GPKG: generates one GeoPackage file with tables for all BAG object types, including code tables to limit the data size and make selections easier. The GPKG is advised if the resulting snapshot also is used in other software, like QGIS.

Configure the format parameter to _MMD_ or _GPKG_.

## generating a snapshot

As mentioned, the _snapshots_ folder contains a set of examples for generating a snapshot.
Select one of these options, adapt it if necessary or make a copy with your requested options and give it a unique name.

After selecting a snapshot example or configuring your own, open this container in the GeoDMS GUI, e.g. the item: _snapshots/nl_status_sel_with_strangevalues_no_height_mmd_

To generate the snapshot double click one of the following items:

- _MaakVolledigeSnapshot_: generates a full snapshot with all object types from the BAG in the configured format (MMD, GPKG), with the _overzicht.txt_ report and, if asked for, the heights.
- _MaakAlleenAdressenTabel_: kept from the time the addresses were a separate table; as the addresses are now part of _bag.mmd_, this writes that same store, without the report and the heights (MMD format only).

Especially the _MaakVolledigeSnapshot_ option can take some time.

## result
The resulting snapshot becomes a folder in your _%SourceDataDir%_/BAG/snapshots.ext/_optional_geo_selection_name_/_date_.new folder.
This contains _bag.mmd_ (and _pandhoogte.mmd_ if you asked for heights) or the GPKG file, and _overzicht.txt_.

We advise to rename the resulting folder to a _%SourceDataDir%_/BAG/snapshots.ext/_optional_geo_selection_name_/_date_ folder.
