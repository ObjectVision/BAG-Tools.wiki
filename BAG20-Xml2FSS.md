The BAG20 Xml2FSS tool has been renamed to [[BAG20 Xml2MMD]], after the storage format it writes since 2026: [MMD](https://github.com/ObjectVision/GeoDMS/wiki/MMD) stores in RD metres instead of [FSS](https://github.com/ObjectVision/GeoDMS/wiki/FSS) files in millimetres.

See [[BAG20 Xml2MMD]] for the current documentation.

Stores written by the FSS version cannot be used with the current [[BAG20 MakeSnapshot]]; convert the xml extract again with Xml2MMD.
