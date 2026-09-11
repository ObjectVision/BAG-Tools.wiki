This page describes how to interpret the results of the Geocode.dms script to [[geocode|GeoCode]] addresses.

## results

The geocoding process results in the following files:
- _FileToBeGeocoded_\_Geocoded.csv, in _%LocalDataDir%_/BAG-Tools/Result: your source file with the primary information for each source address added.
- _result_meta.csv_, in _%LocalDataProjDir%_: meta information per geocode level.
- _result_per_buurt.csv_, _result_per_wijk.csv_ and _result_per_gemeente.csv_, in the same folder: per CBS region its code and name, the number of BAG addresses in it and the number of your addresses geocoded into it.
- an .xml file next to the result with the GeoDMS version, the configuration and the git revision the result was made with.

This [[page|How to use the geocode script]] describes how to use the geocode script.

## the geocoded file

The result file contains all columns of your source file, in their original order and spelling, followed by the CBS region codes **buurt_code**, **wijk_code** and **gemeente_code** of the found location, and the following extra attributes:
- **level_code**: the level at which an exact match against the [[BAG]] was made. In the GeoDMS GUI you can view the levels with their description by double clicking on the item: Classifications > level. This presents a table with for each code which address fields are used in the matching (_order_ column). The level_code is a quality indicator for the result, a low code means a high quality geocoding result and vice versa. Based on your application you can decide up to which level you find the results acceptable. A value of -1 for this attribute indicates no match could be found for this source address.
- **X,Y**: the primary result of the geocoding, a X and Y coordinate in [RD](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten). The attribute _aggtype_ in the table mentioned for level_code indicates if the X,Y coordinates of the aggregations of the BAG are calculated with the mean (aggtype is 0) or median (aggtype is 1) function.
- **count**: the number of addresses in the BAG used for your matching result. For matchings against all address fields in the BAG this number is always 1.
- **var**: the sum of the variances in X and Y direction for the addresses in the BAG used for your matching result. For matchings against all address fields in the BAG this variance is always 0. The variance can be used as quality indicator. A low variance of the XY points for the BAG addresses used in your matching indicates a better quality geocoding result.
- **nummeraanduiding_id**: if the count is 1, the identification of the matched BAG nummeraanduiding.
- **bag_postcode, bag_straatnaam, bag_huisnummer, bag_huisletter, bag_toevoeging, bag_woonplaatsnaam**: the official BAG address fields, given when all BAG addresses used for the match agree on them, so always when the count is 1.
- **bag_pand_footprint, bag_vbo_oppervlak, bag_pand_bouwjaar, bag_pand_hoogte**: under the same rule, the footprint of the pand in square metres, the surface of the verblijfsobject in square metres from the BAG, the bouwjaar of the pand, and its height in cm from the PHN (empty if the pand is not in the PHN).

## result_meta.csv

This meta file describes for each geocode level the:

- **code**: used as level_code in the geocoded file
- **omschrijving**: on which address fields the match is made
- **aantal**: the number of records in your source file matched at this level
- **gemiddeld aantal adressen**: average number of BAG addresses used in the aggregation of this level
- **gemiddelde variantie**: average of the sum of the variance in X and Y direction of the BAG addresses used in the aggregation of this level
- **percentage**: the percentage of the records in your source file matched at this level
- **percentage cumulatief**: the cumulation of the percentages matched up to this level
- **aggregatie type**: how the X and Y coordinates are aggregated for this level, mean or median
