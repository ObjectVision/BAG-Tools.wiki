[*BAG Toolkit*](BAG_Toolkit_2.2 "wikilink") GeoCode

The GeoCode tool is used to add point geometry information ([RD
coordinates](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten))
from the [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
to administrative addresses. There are many (on line) geocode services;
the GeoCode tool is specifically useful to:

-   process csv files with (large numbers of) addresses
-   get also information on which address fields were used for each
    geo-reference.

The tool is developed in cooperation with the [Spinlab department of the
VU](https://spinlab.vu.nl/), see also: [GeoDMS
BAG-Geocoder](https://spinlab.vu.nl/support/tools/geodms-bag-geocoder).

The tool is both part of the [BAG Toolkit
1.1](BAG_Toolkit_1.1 "wikilink") as the [BAG Toolkit
2.2](BAG_Toolkit_2.2 "wikilink"), as the same tool can be used for both
versions of the [BAG](BAG "wikilink").

## geocoding process

The Geocode tool aims to match administrative addresses in a source file
to addresses of the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") on all or
a subset of address fields. The tool starts with two preparatory steps:

1.  First irrelevant characters preventing exact matches are removed,
    for example spaces in zip codes or single quotes in street names.
    Special characters like ë or á or replaced by their base characters
    (e and a). This is done both in the
    [BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
    addresses and in the addresses of the source file.
2.  Next it replaces parts of the addresses in the source file, in order
    to get an exact match on addresses like dorpstr. and dorpstraat or
    1e Jan Steenstraat versus eerste Jan Steenstraat.

The actual geocoding is a step wise process of confronting source
addresses towards
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
addresses. In the default configuration the first confrontation is on
all address fields.

For the source addresses with an exact match, the resulting XY and meta
information is added. If there is no exact match, the process continues
with the next geocode level, in which one or more address fields or
skipped from the matching condition.

In the default configuration this process continues towards the level
where there is only a match with the woonplaats. See for all levels the
Geocode.dms configuration file item: *niveau/volgorde*.

Confronting source addresses towards the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") on a
subset of the address fields means confronting towards an aggregation of
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink")
addresses.

A match on only PC6 for instance means matching against around 450.000
PC6 records, aggregated from more than 9.000.000 addresses.

The count of the number of
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") addresses
and the variance in X and Y direction are added as meta data for each
source file record to the results.

## caching

The first time you geocode a source file to a snapshot of the
[BAG](Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink"), the
required aggregations of the BAG are made.

As these aggregations are stored in your
[CalcCache](CalcCache "wikilink"), the next geocode process with the
same snapshot will be substantially faster.

## using script and interpreting results

-   [How to use the script](How_to_use_the_geocode_script "wikilink")
-   [How to interpret the
    results](How_to_use_the_interpret_the_geocode_results "wikilink")

## requirements/licensing/download

-   See [BAG Toolkit](BAG_Toolkit_2.2 "wikilink")