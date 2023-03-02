This page describes how to use the BAG20_MakeSnaphot.dms script to make a [[BAG20 MakeSnapshot]].

## steps

1. Make sure your _%SourceDataDir%_/BAG/_date_/FSS folder contains FSS folders for each BAG object type, resulting from [[BAG20 Xml2FSS]].

2. Configure the code lines (in the top of the BAG20_MakeSnapshot.dms scriptfile):

<pre>// te configureren
parameter&lt;string&gt; BAG_Date            := '20230113';
parameter&lt;string&gt; Snapshot_Date_Input := '20230101';
//</pre>

Adapt the **BAG_Date** to the date for the downloaded BAG source, also configured as date in the [[BAG20 Xml2FSS]] script.
The source FSS files for making the snapshot will now be read from the FSSDir, configured as:  <BR><I>'%SourceDataDir%/BAG20/' + BAG_Date + '/fss'</I>;<BR> If the results of [[BAG20 Xml2FSS]] are saved in another folder, adjust also the FSSDir.

The **Snapshot_Date_Input** defines for which date the snapshot is made. Always chose a date before the BAG_Date.

For both parameters use the _yyyymmdd_ format. In this example the BAG data was downloaded at the 13th of January 2023 from which a snapshot is made for the 1th of January 2023. 

After opening the BAG20_MakeSnaphot.dms script in the GeoDMS GUI, the snapshots folder contains a set of examples for generating a snapshot, with different options. A template _MakeSnapshot_ is configured for each example with as first parameter always the date for which the snapshot is made.  

The other parameters define the snapshot options, described in the next paragraphs.

### Geographic selection (second parameter)

If the second parameter is configured to _False_, the snapshot is generated for the whole of the Netherlands. 

To configure a geographic selection, set this second to _True_. 

<details><summary> A geographic selection can be configured in two ways:</summary>

- 1. Use an ESRI polygon shapefile: <BR>The easiest way is to replace the file ./data/geo_sel.shp in your project folder with the ESRI polygon shapefile you want to use for the selection. If you want to keep this file at another location, you can also adjust the StorageName configured for the _geo_selectie_ item to refer to this location.      

- 2. Define a rectangle (all vbo's and related objects within the rectangle will be selected): <BR>
By default this ways of selecting is in comments and not active. First uncomment the codeblock starting with _nrofrows = 1_ till the comment:<BR> 
_// Voorbeeld voor het lezen van een geo_selectie uit een shape file_<BR>  
And comment the codeblock starting with <I>:	StorageName     = "%ProjDir%/data/geo_sel.shp"</I> till the <I>container typeringen</I>.   

Next Set the The _x_min_, _x_max_, _y_min _and _y_max_ parameters for the requested extent in the container: geo_selectie/pointset.
 the label [parameter](parameter "wikilink") in
this same [container](container "wikilink"), this label will become a
subfolder in the resulting snapshot folder II) Read a polygon from, for
instance a [ESRI Shapefile](ESRI_Shapefile "wikilink"), by configuring
(all vbo's and related objects within the polygon will be selected):

-   Comment (with the combination /\* starting the comments and \*/ for
    ending) the code lines, starting from:

`nrofrows = 1`

until

[`attribute`](attribute "wikilink")`<.>              ordinal  := id(.);`
`       }`
`   }`

-   Uncomment the code lines starting from:

[`StorageName`](StorageName "wikilink")`     = "%SourceDataDir%/CBS/gem_Nieuwegein/ng.shp"`

until

[`attribute`](attribute "wikilink")` geometry (poly);`
`   } `

and configure the path to the shape file used for the selection.

-   The label [parameter](parameter "wikilink") in this same
    [container](container "wikilink"), this label will become a
    subfolder in the resulting snapshot folder
</details>

### Status selection (third parameter)

The BAG contains (meta) information on the states of objects. Selections
can be made on the states, for instance to exclude buildings still under
construction.

If the third [parameter](parameter "wikilink") is configured as False,
the snapshot is generated for all states of all objects. To configure
with state selections, set this third [parameter](parameter "wikilink")
to True.

The states selections can be configured in with the [data
items](data_item "wikilink"):
*typeringen/status/objecttype/elements/Values* (the default selection
states are from [Vesta ](Vesta "wikilink")(October 2018)).

### Filter expected data errors (fourth parameter)

Although the quality of the [BAG](BAG "wikilink") increases, still data
errors do occur. In the snapshot you can choose to filter out these
probable data errors.

If you want to use the snapshot for solving data errors in the BAG, this
is not advised. In most other cases it is advised.

Configure this parameter to True to filter the probable data errors and
False to keep the probable errors in the snapshot.

The current version of the filtering, filters on tree aspects:

1.  the area of panden should be smaller than 10.0000.000 square meters,
    such large panden are unlikely and cause problems in deriving the
    woonpand_type attribute
2.  the length and width of the panden should be smaller than 5000
    meters, such panden are also unlikely
3.  the centroid of the panden should be located in the Netherlands

Other filters can be added.

### Height information (fifth parameter)

Information on the height of panden can be added to the snapshot.
Configure the fourth [argument](argument "wikilink") to True if height
information is desired and to false if not so.

The height information is derived from the PHN (Pand Hoogtes Nederland)
database, which is derived from the AHN 3. You need to:

-   download the
    [PHN](https://www.geodms.nl/downloads/PHN/PHN_20210101.fss.zip)
-   unzip the downloaded file in your %SourceDataDir%/PHN folder, see
    also [folders and
    placeholders](Folders_and_Placeholders "wikilink")

before a snapshot with height information can be generated.

## Generating a snapshot

Choose a snapshot option (e.g.
snapshot_date_geo_selectie_status_selectie_alle_attributen) from one of
the 6 examples (or configure your own option with your selection of
[parameters](parameter "wikilink")).

4\. Open this [container](container "wikilink") and double click on the
item:

-   MaakVolledigeSnapshot: for a full snapshot
-   MaakAlleenAdressenTabel; for only the adressen tabel (used for
    [geocoding](GeoCode "wikilink"))

Especially the MaakVolledigeSnapshot option can take some time.

5\. The resulting snapshot becomes a folder in your
%SourceDataDir%/BAG/snapshots.ext/optional_geo_selection_name/date.new
folder.

Rename this to a
%SourceDataDir%/BAG20/snapshots.ext/optional_geo_selection_name/date
folder (or
%SourceDataDir%/BAG/snapshots.ext/optional_geo_selection_name/date
folder for [BAG](BAG "wikilink") 1.0)