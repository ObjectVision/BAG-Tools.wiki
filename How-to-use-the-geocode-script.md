This page describes how to use the Geocode.dms script to [[geocode|GeoCode]] addresses.

The script matches the addresses in a csv file against the addresses of the BAG. It reads the stores written by [[BAG20 Xml2MMD]] (the full history) and selects the state of the BAG at a reference date itself, so no snapshot is needed.

The configuration requires GeoDMS 20.23.1 or later: its root container carries the IntegrityCheck `GeoDMSVersion() >= 20.23`, so an older version stops with `IntegrityCheck : 'GeoDMSVersion() >= 20.23' is not true` before anything is read.

## steps

1. Make sure you generated the MMD stores with the [[BAG20 Xml2MMD]] script.

2. Configure the **BAG source and the reference date**. Open _Geocode.dms_ (in the cfg subfolder of the [download](https://github.com/ObjectVision/BAG-Tools)) in a text editor and adjust the items in the container _ModelParameters_:

<pre>
parameter&lt;string&gt; BAG_date     := '<I>20261008</I>';
parameter&lt;string&gt; BAG_StoreDir := '%BAG_DIR%/BAG_' + BAG_date + '_History';
</pre>

_BAG_date_ (format _yyyymmdd_) is used twice: as the reference date for which the state of the BAG is selected, and in the folder name of the stores to read. _BAG_StoreDir_ must point at the history folder written by Xml2MMD, which holds one store per object type: _nummeraanduiding.mmd_, _openbareruimte.mmd_, _woonplaats.mmd_, _pand.mmd_, _vbo.mmd_ and the two plaats stores. _BAG_DIR_ is an overridable setting at the bottom of _Geocode.dms_, by default _%SourceDataDir%/BAG_; point it at the folder where your history stores live rather than editing the path here.

The store has to come from the current Xml2MMD. An older one is laid out differently, with the identificatie and the status as strings where a `uint64` and a classification are expected, and with other item names in the vbo store, and the geocoder then stops with `Unknown identifier 'selection/identificatie'`. That message names the last link, not the cause; the first `[E]` line in the log says which store or item could not be read.

3. Configure the **source file** with the addresses to be geocoded, in the same container:

<pre>
parameter&lt;string&gt; PathToFileToBeGeocoded := '%SourceDataDir%/adres';
parameter&lt;string&gt; FileToBeGeocoded       := 'to_be_geocoded'; // .csv is appended later
parameter&lt;string&gt; FieldSeparator         := ';';
</pre>

The source file needs to be a .csv text file with a header line naming the address fields (see 4). The default delimiter is the semicolon (;); a comma (,) can also be used, in that case configure ',' for _FieldSeparator_.

4. Check the **address field names** in the header of your source file. The script looks the fields up by name, case insensitive, and accepts the following alternatives:

- **straatnaam** or **straat**: for street names (straatnaam)
- **huisnummer** or **huisnr**: for house numbers (huisnummer)
- **huisletter**: for the house letter (huisletter)
- **huisnummertoevoeging**, **toevoeging** or **huistoevoeging**: for the addition (toevoeging)
- **postcode**: for the zip code (postcode)
- **woonplaats**, **woonplaatsnaam** or **plaats**: for the place (woonplaats)

A field that is missing from the header is treated as empty for every record; the matching then starts at the levels that do without it. Fields with other names are ignored, but they come back untouched in the result file. Other columns can be present in any order. We advise to adjust the header of your source csv file to these names rather than the script.

5. Provide the **CBS region codes and pand heights** the result is enriched with, or switch them off:
     - The buurt, wijk and gemeente codes come from the CBS gebiedsindelingen GeoPackage, read from _%RSo_DataDir%_/RegioIndelingen/cbsgebiedsindelingen_year_.gpkg, with the year configured as _CBS_RegioIndelingenJaar_. _RSo_DataDir_ is a `ConfigSettings/Overridable` setting at the bottom of _Geocode.dms_ that defaults to _%SourceDataDir%/RSopen_; set it to the folder where you keep these files.
     - The pand heights come from the PHN stores in _%RSo_DataDir%_/Vastgoed, the year configured as _pand_hoogte_jaar_ in _cfg/Geocode/BAG.dms_, with an older PHN as fallback for panden that are not yet in it.

6. Save the changes and open _Geocode.dms_ in the GeoDMS GUI. Double click the item _Results/GeocodedFile/result_ to **geocode the addresses** and write the result file.

This will start the geocoding process and result in your source file extended with the XY coordinates, the CBS region codes and a set of meta information attributes.

The result is stored as _%LocalDataDir%_/BAG-Tools/Result/_FileToBeGeocoded_\_Geocoded.csv (by default under C:/LocalData), see [Folders-and-Placeholders](https://github.com/ObjectVision/GeoDMS/wiki/Folders-and-Placeholders). Next to it, in _%LocalDataProjDir%_, the script writes _result_meta.csv_ with the counts per matching level and _result_per_buurt.csv_, _result_per_wijk.csv_ and _result_per_gemeente.csv_ with the counts per CBS region.

This [[page|How to interpret the GeoCode results]] describes how to interpret the geocoding results.

## troubleshooting

If updating the item _Results/GeocodedFile/result_ results in an error, check if:

1. _ModelParameters/BAG_StoreDir_ refers to a history folder with the stores written by the current [[BAG20 Xml2MMD]]: _nummeraanduiding.mmd_, _openbareruimte.mmd_, _woonplaats.mmd_, _pand.mmd_ and _vbo.mmd_, each one store per object type.
2. _ModelParameters/PathToFileToBeGeocoded_ and _FileToBeGeocoded_ refer to your source file, without the .csv extension in the file name.
3. your source file is a valid csv file with the delimiter configured as _ModelParameters/FieldSeparator_, and its header uses the field names listed under step 4.
4. the CBS GeoPackage and the PHN stores of step 5 are where _RSo_DataDir_ points.

After solving, ignore the error(s) and reload the configuration file.
